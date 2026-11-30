---
title: "Claude 프롬프트 캐시를 깨뜨리지 않는 게이트웨이, claude-lb"
subtitle: "일반 LLM 프록시가 입력 비용을 2배로 늘리는 이유와 프리픽스 해시 어피니티 설계 기록"
date: 2026-11-30
category: "기록"
description: "Claude Code와 Anthropic API를 여러 키로 묶을 때 일반 라운드 로빈 프록시가 프롬프트 캐시를 깨뜨리는 구조, system+tools+첫 유저 턴 해시 기반 어피니티와 5h/7d 통합 쿼터 예측으로 claude-lb를 설계한 기록."
repo: "claude-lb"
date_basis: "발행일"
---

Claude Code나 Anthropic API를 여러 키로 묶어 쓰기 위해 일반 LLM 프록시(라운드 로빈 등)를 앞에 붙이면, 한 가지 이상한 현상이 생긴다. `429` 레이트 리밋은 확실히 줄어들고 가용성도 좋아지는데, **입력 토큰 비용이 조용히 2배 가까이 늘어난다.**

프록시의 버그가 아니다. 일반 로드밸런서의 분산 방식과 Anthropic 프롬프트 캐시의 격리 구조가 정면으로 충돌하기 때문이다. 이 문제를 풀기 위해 `codex-lb`에서 영감을 받아 Anthropic API와 Claude 구독에 특화한 셀프호스팅 게이트웨이 [`claude-lb`](https://github.com/softkleenex/claude-lb)를 만들었다.

![claude-lb 대시보드 — 프롬프트 캐시 절감액, 예상 비용, 5시간/7일 구독 잔여 용량과 주간 페이스를 한 화면에서 보여준다](/assets/claude-lb/dashboard-light.png)

## 1. 프롬프트 캐시는 "키 단위"로 격리된다

Claude Code처럼 20턴 이상 이어지는 코딩 세션에서는 시스템 프롬프트, MCP·툴 스키마, 누적 대화 기록이 전체 입력 토큰의 **80~95%**를 차지한다. Anthropic 프롬프트 캐시의 단가 구조는 다음과 같다.

- **캐시 쓰기 (Write)**: 기본 입력 단가의 `1.25×` (5분 TTL 기준)
- **캐시 읽기 (Read)**: 기본 입력 단가의 `0.1×` (구간에 따라 `0.025×`)

문제는 **이 캐시가 API 키(계정)별로 완전히 격리**된다는 점이다. 3개의 API 키(A, B, C)를 라운드 로빈으로 돌리면 요청이 아래처럼 튄다.

```text
[일반 라운드 로빈 (키 3개)]
1턴  ──▶ 키 A  (캐시 쓰기 1.25×)
2턴  ──▶ 키 B  (캐시 쓰기 1.25× · 미스)
3턴  ──▶ 키 C  (캐시 쓰기 1.25× · 미스)
4턴  ──▶ 키 A  (5분 만료 시 다시 1.25×)

[Prefix-Hash Affinity (claude-lb)]
1턴  ──▶ 키 A  (캐시 쓰기 1.25×)
2턴  ──▶ 키 A  (캐시 읽기 0.10×)
3턴  ──▶ 키 A  (캐시 읽기 0.10×)
...
20턴 ──▶ 키 A  (캐시 읽기 0.10×)
```

숫자로 계산하면 차이가 바로 드러난다. **50,000 토큰의 캐시 가능 프리픽스**(시스템 프롬프트 + 툴 정의 + 읽은 파일)를 **20턴** 동안 호출할 때(Sonnet급 기본 입력 `$3 / 1M` 기준, 신규 턴 증분 제외):

| 라우팅 방식 | 캐시 쓰기 (`1.25×`) | 캐시 읽기 (`0.1×`) | 프리픽스 입력 비용 |
| --- | --- | --- | --- |
| **단일 키 / Prefix-Hash Affinity** | 1턴 (50K 토큰) | 19턴 (950K 토큰) | **$0.47** |
| **3키 라운드 로빈 (5분 내 연속 호출)** | 3턴 + 증분 재쓰기 | ~17턴 부분 적중 | **~$0.95 – $1.25** |
| **3키 라운드 로빈 (턴 간격 2분↑, 5분 TTL 만료)** | 20턴 (1,000K 토큰) | 0턴 | **$3.75** |

같은 모델, 같은 프롬프트, 같은 응답인데 캐시 지역성(locality)을 잃은 것만으로 입력 비용이 **2~8배**까지 벌어진다.

## 2. 클라이언트 수정 없이 대화를 고정하는 법: Prefix-Hash Affinity

가장 단순한 해법은 클라이언트가 `X-Session-Id` 헤더를 보내게 하는 것이지만, Claude Code나 공식 Anthropic SDK에 커스텀 헤더를 끼워 넣는 것은 현실적이지 않다. `ANTHROPIC_BASE_URL` 하나만 바꿔 바로 붙을 수 있어야 한다.

대신 **요청 본문에서 절대 변하지 않는 앞부분(Cacheable Prefix)**을 해싱하면 클라이언트 협조 없이 같은 대화를 식별할 수 있다. 대화가 1턴에서 20턴으로 길어져도 아래 세 가지는 바이트 단위로 동일하다.

1. `system` 프롬프트
2. `tools` 정의
3. **첫 번째 user 메시지**

이 세 요소의 해시를 세션 키로 쓰면 두 가지가 동시에 해결된다.

- **1턴과 20턴이 정확히 같은 해시**를 만들어 같은 업스트림 계정에 고정된다.
- 같은 저장소에서 시작한 **다른 대화는 첫 user 메시지가 다르므로 자연스럽게 다른 계정으로 분산**된다.

여기에 **Rendezvous Hashing(HRW)**을 폴백으로 두었다. 인메모리 매핑이 비어 있는 콜드 스타트나 재시작 직후에도 Redis 같은 외부 저장소 없이 같은 계정을 찾고, 풀에 계정이 추가·제거돼도 전체 대화의 `~1/N`만 이동하고 나머지는 캐시를 유지한다. 물론 고정된 계정이 `429`나 `529`를 반환하면 어피니티는 소프트 힌트로만 작동하므로 즉시 다음 정상 계정으로 페일오버한다.

## 3. 구독과 API 키를 한 풀에서 다룰 때 부딪힌 두 가지

Console API 키만 묶을 때는 단순 RPM/TPM과 `429` 쿨다운으로도 어느 정도 굴러간다. 하지만 Claude Pro·Max 구독 계정을 Console API 키와 같은 풀에 넣으면 두 가지가 새로 필요하다.

**5시간 / 7일 통합 쿼터 수학.** Anthropic은 응답 헤더(`anthropic-ratelimit-unified-*`)로 5시간 롤링 윈도우와 7일 주간 쿼터 사용률을 내려준다. `claude-lb`는 매 응답마다 이 헤더를 파싱해 `QuotaHistory` 스냅샷을 쌓고, EWMA 소진 속도로 리셋 전 고갈 위험(`safe` / `warning` / `danger` / `critical`)을 계산한다. 여기에 `burn_first` / `normal` / `preserve` 정책과 계정별 `spend_cap_usd`를 결합해 곧 리셋되는 구독 쿼터를 먼저 쓰고 초과분만 Console API 키로 넘길 수 있게 했다.

**비공식 OAuth 스푸핑을 쓰지 않는 트랜스포트.** 구독 계정을 프록시할 때 퍼스트파티 OAuth 클라이언트를 흉내 내는 방식은 취약하고 정책 리스크가 크다. `claude-lb`는 OAuth 클라이언트 상수를 코드에 넣지 않고, 구독 계정은 격리된(`0700`) 프로필의 순정 `claude` CLI 프로세스로 실행한다. 내장 툴은 꺼 두고 클라이언트 툴 정의가 `tool_use` / `tool_result`로 깔끔하게 왕복하도록 변환한다.

![계정 관리 화면 — 계정별 5시간/7일 잔여량, 리셋 카운트다운, 지출 상한, 학습된 모델 가용성을 한눈에 본다](/assets/claude-lb/accounts.png)

## 4. 다른 프록시와의 차이

범용 멀티 프로바이더 게이트웨이는 Anthropic을 여러 OpenAI 호환 백엔드 중 하나로 취급한다. `claude-lb`는 범용성을 포기하고 Anthropic API와 Claude 구독에만 집중했다.

| | `claude-lb` | LiteLLM | CLIProxyAPI |
| --- | --- | --- | --- |
| **초점** | Anthropic API + Claude 구독 | 100+ LLM 프로바이더 | 멀티 프로바이더 CLI / OAuth 프록시 |
| **프롬프트 캐시 어피니티** | 프리픽스 해시 고정 + 모델별 절감액 계산 | 일반 로드밸런싱 | 라운드 로빈 / 페일오버 |
| **구독 트랜스포트** | 격리된 순정 `claude` CLI (스푸핑 없음) | API 키 / 클라우드 IAM | OAuth / CLI 릴레이 |
| **쿼터 & 페이싱** | 5h/7d 통합 헤더, EWMA 소진 예측, `spend_cap_usd` | RPM/TPM & USD 예산 | 429 쿨다운 페일오버 |
| **배포 구조** | 단일 Python 패키지 + 내장 React UI (SQLite/Postgres) | 프록시 + Postgres/Redis | 단일 Go 바이너리 |

## 10초 만에 로컬에서 확인하기

외부 통신이나 API 키 없이 시뮬레이터 업스트림으로 대시보드와 라우팅을 바로 띄워 볼 수 있다.

```bash
uvx claude-lb demo
# 또는
docker run --rm -p 2457:2457 ghcr.io/softkleenex/claude-lb demo
```

실제 Claude Code 연동은 `claude-lb setup claude-code` 한 줄로 클라이언트 키(`clb_...`)를 발급하고 `settings.json` 스니펫을 출력한다. 전체 코드와 문서는 [github.com/softkleenex/claude-lb](https://github.com/softkleenex/claude-lb)에 MIT 라이선스로 공개해 두었다.
