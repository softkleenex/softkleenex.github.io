---
title: "웹 미니게임 해커톤 회고"
subtitle: "클릭 하나로 끝내는 원 버튼 보스전 Just One Click"
date: 2026-06-28
category: "DACON"
description: "DACON 월간 웹 미니게임 해커톤 참가 기록. 스킬트리와 스테이지를 전부 버리고 원 버튼 패링이라는 코어 루프 하나에 몰아넣은 스코프 관리 판단을 정리했다."
repo: "dacon-webgamming"
date_basis: "저장소 생성일"
---

DACON 월간 해커톤 웹 미니게임 챌린지 참가 기록이다. 주제는 “10분 안에 중독시켜라”였고, 여기서 만든 게임 컨셉은 `Just One Click`, 원 버튼 보스 킬러였다. 복잡한 조작, 성장 시스템, 맵 이동을 버리고 클릭 또는 스페이스바 하나로 패링, 반격, 재도전을 모두 처리하는 초고속 아케이드 게임을 목표로 했다.

ML 대회와는 완전히 다른 종류의 작업이었다. 점수식이나 CV가 아니라, 사용자가 첫 3초 안에 규칙을 이해하고 다시 플레이하고 싶어지는지가 중요했다. 그래서 기획의 중심을 “새로운 시스템을 많이 넣기”가 아니라 “하나의 core loop를 손맛 있게 만들기”에 두었다. 점수식이 없는 작업은 [한화생명 공모전 LifeTwin AI](/posts/hlftc/)와 [THE COLOR HOUSE 제작기](/posts/2026-the-color-house/)에도 있다. 세 건 모두 평가가 숫자가 아니라 사람의 판단이었다.

## 기획 판단

해커톤 문서에서 가장 강하게 잡은 원칙은 스코프 최소화였다. 미니게임은 아이디어가 커지기 쉽다. 스킬트리, 여러 보스, 스테이지, 아이템, 랭킹 시스템을 넣기 시작하면 짧은 기간 안에 완성도와 안정성을 같이 잃을 수 있다. 그래서 단일 화면, 단일 보스, 단일 입력으로 줄였다. 같은 해에 게임을 푸는 쪽으로 붙은 기록은 [2026 NYPC 회고록](/posts/2026-nypc-retrospective/)이다. 그쪽은 전략 게임을 사람이 아니라 봇으로 플레이하는 문제였다.

대신 남은 시간을 피드백에 몰았다. 패링 성공 시 파티클, 화면 흔들림, hit stop, floating text, 콤보 증가, 보스 체력 감소가 동시에 터지게 했다. 실패 시에는 하트가 줄고 콤보가 초기화되며 바로 재시작할 수 있게 했다. 게임의 깊이는 방대한 컨텐츠가 아니라, 짧은 루프가 얼마나 즉각적으로 반응하는지에서 나오도록 설계했다.

## 구현

구현은 Vite와 Vanilla TypeScript, HTML5 Canvas 2D API로 했다. 별도 게임 엔진을 쓰지 않고 직접 game loop, projectile update, collision, boss phase, particle, floating text를 구성했다. 오디오는 Web Audio API로 합성해서 외부 사운드 에셋 의존도를 줄였다.

보스는 체력에 따라 phase가 바뀐다. phase 1은 기본 단발 투사체, phase 2는 빠른 확산탄과 laser charge, phase 3은 더 빠른 곡선 투사체와 강한 압박을 사용한다. 플레이어는 마우스 위치 또는 터치 위치를 따라 좌우로 움직이고, 클릭/스페이스 입력으로 짧은 parry window를 연다. 이 타이밍에 투사체나 laser가 닿으면 반사되어 보스에게 damage가 들어간다.

그 “강한 압박”을 숫자로 보면 어디서 오는지 분명해진다. 보스 HP는 `4000`이고, `2800` 아래에서 phase 2로, `1200` 아래에서 phase 3으로 넘어간다. 발사 간격은 `500ms`에서 `350ms`, `200ms`로 줄고 한 번에 나가는 탄은 1발, 2발, 3발로 늘어난다. 두 값을 합치면 탄과 탄 사이 평균 간격이 `500ms`에서 `175ms`, `66.7ms`가 된다. 7.5배다.

![src/main.ts 의 보스 페이즈별 공격 상수. 발사 간격은 500ms에서 350ms, 200ms로 줄고 한 번에 나가는 탄은 1발에서 2발, 3발로 늘어, 탄과 탄 사이 평균 간격이 500ms에서 175ms, 66.7ms가 된다. 반면 패링 창 180ms와 쿨다운 150ms는 페이즈와 무관하게 고정이다. 페이즈 2부터 이미 탄 간격이 패링 창보다 짧아진다.](/assets/dacon-webgamming/boss-phase-pressure.png)

반면 플레이어 쪽은 `parryMaxDuration` 180ms 하나로 고정돼 있다. 패링이 끝나면 150ms 쿨다운이 걸리고 그동안은 입력이 아예 먹지 않으니, 아무리 빨리 눌러도 330ms에 한 번이 최대다. phase 3에서는 그 한 주기가 지나가는 동안 탄이 다섯 발 가까이 날아온다.

난이도 곡선을 만들 손잡이가 플레이어 쪽에는 없다. 입력을 하나로 줄였으니 당연한 결과이고, 그래서 곡선은 전부 보스 쪽 숫자 세 개 — 간격, 탄 수, 속도 — 로만 만들어졌다. 조작을 단순하게 만든 대가를 튜닝 쪽에서 치른 셈이다.

시각적 스타일은 네온 아케이드 쪽으로 잡았다. 화면 전체 grid, 보스 glow, laser warning, CRT 느낌의 UI, 파티클 폭발 같은 요소는 모두 “규칙 설명 없이도 지금 무슨 일이 벌어졌는지 보이게 하자”는 목적이었다.

## 회고

가장 잘한 판단은 아이디어를 끝까지 줄인 것이다. 기획 문서에는 여러 후보가 있었지만, 최종적으로 원 버튼 패링 액션을 선택하면서 구현 경로가 선명해졌다. 덕분에 조작, 충돌, 보스 패턴, 사운드, 연출이 같은 방향으로 쌓였다.

아쉬운 점은 playable demo와 gameplay capture까지 이어지는 공개 산출물 정리가 늦었다는 점이다. 코드는 GitHub에 공개했지만, 포트폴리오로 쓰려면 실제로 눌러볼 수 있는 배포 URL과 짧은 gameplay capture까지 붙여야 완성도가 훨씬 좋아질 것이다.

이 작업은 이후 경쟁형 ML 대회에도 은근히 도움이 됐다. 해커톤에서는 “작게 만들고, 빨리 확인하고, 사용자가 느끼는 핵심 피드백에 집중한다”는 감각이 중요하다. ML에서도 feature를 무작정 늘리기보다, 점수를 움직이는 가장 짧은 loop를 찾아야 한다는 점에서 꽤 닮아 있었다.

## 더 읽을거리

기획을 원 버튼 패링으로 줄이기까지의 후보들은 [docs/IDEAS.md](https://github.com/softkleenex/dacon-webgamming/blob/HEAD/docs/IDEAS.md)에, 최종 발표 자료는 [docs/PITCH_DOCUMENT.md](https://github.com/softkleenex/dacon-webgamming/blob/HEAD/docs/PITCH_DOCUMENT.md)에 남아 있다.

게임 로직 전체는 [src/main.ts](https://github.com/softkleenex/dacon-webgamming/blob/HEAD/src/main.ts) 한 파일이고, phase 전환과 parry window 판정도 여기 들어 있다. 사운드는 [src/audio.ts](https://github.com/softkleenex/dacon-webgamming/blob/HEAD/src/audio.ts)에서 Web Audio API로 직접 만들었다.
