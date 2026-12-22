# 조정훈 | Unity 클라이언트 개발자

수치는 데이터로, 규칙은 구조로 만드는 개발자입니다.

**[포트폴리오 보기](https://rgovernment.github.io/portfolio/)** · [요약 페이지](https://rgovernment.github.io/portfolio/summary.html) · [GitHub](https://github.com/RGovernment) · jjhs1215@naver.com

엘리베이터를 타고 층별로 둘러보는 포트폴리오입니다. 짧게 보고 싶다면 요약 페이지를 봐 주세요.

## 층별 안내

| 층 | 이름 | 내용 |
|:---:|---|---|
| 3 | 체험하기 | **포션 공방**: 기술을 섞으면 그 기술로 만든 게임이 나옵니다.<br>**보스방**: NoMorePotion의 공격 선택기를 직접 조작해 봅니다. |
| 2 | 포트폴리오 | 게임 프로젝트 4개 |
| 1 | 소개 | 소개, 이력, 자기소개 |
| B1 | 트러블 슈팅 | 문제 8건의 증상, 원인, 해결, 배운 점 |

## 프로젝트

| 프로젝트 | 장르 | 인원 | 기간 | 맡은 일 | 링크 |
|---|---|---|---|---|---|
| **NoMorePotion** | 멀티플레이 생존 액션 | 4인 | 2026.11.02 ~ 12.08 | 몬스터 AI와 보스, 몬스터 네트워크 동기화, 인벤토리와 포션 조합 화면 | [영상](https://youtu.be/Irb2ha07Dd0) · [코드](https://github.com/RGovernment/NoMorePotion) |
| **드래곤 슬레이어** | 3D 협동 보스 레이드 | 4인 | 2026.10.12 ~ 10.23 | 스킬 이펙트와 피격 판정, 스킬 생성과 쿨타임 동기화 | [영상](https://youtu.be/MAZayIe3OFw) · [코드](https://github.com/RGovernment/BossRaid) |
| **코인 히어로** | 턴제 덱빌딩 로그라이크 | 1인 | 2026.08.27 ~ 09.09 | 기획부터 빌드까지 전부 | [영상](https://youtu.be/LbQ4IRsDlQc) · [코드](https://github.com/RGovernment/CoinHero) |
| **라스트 매지션** | 턴제 로그라이크 | 3인 | 2026.08.03 ~ 08.11 | 씬 전환 로딩, 플레이어와 스킬, 타이틀 연출 | [영상](https://youtu.be/2JqrTg7JXtc) · [코드](https://github.com/RGovernment/LM) |

## 기술

- **엔진, 언어**: Unity 6, C#
- **네트워크**: Photon PUN
- **구조, 데이터**: FSM, UniTask, Newtonsoft Json, AES 암호화
- **연출**: DOTween
- **협업**: Git 브랜치와 PR

## 이 페이지의 구조

HTML, CSS, JavaScript와 Three.js(r128)로 만들었고, 빌드 과정 없이 GitHub Pages에서 바로 열립니다.

기획과 내용은 직접 정했고, 페이지 구현에는 Claude를 활용했습니다.

| 파일 | 역할 |
|---|---|
| `index.html` | 엘리베이터 (첫 화면) |
| `potion.html` | 3층 포션 공방. `index.html` 안에서 열립니다. |
| `summary.html` | 요약 페이지. 이력, 자기소개, 프로젝트 상세 글의 원본입니다. |
| `images/` | 프로젝트 화면과 시연 영상 |

- **엘리베이터는 상태 머신으로 움직입니다.** 대기, 문 닫힘, 이동, 문 열림을 차례로 거치고, 여러 층을 누르면 가던 방향의 층부터 들릅니다.
- **글은 한 곳에서 관리합니다.** 엘리베이터는 이력, 자기소개, 프로젝트 상세, 트러블 슈팅 글을 `summary.html`에서 읽어 옵니다.
- **보스방은 게임의 규칙을 옮긴 데모입니다.** 사거리, 쿨타임, 가중치는 NoMorePotion의 스킬 데이터와 같고, 쿨타임만 3배 빠르게 흐릅니다. 공격을 고르는 방식은 [AttackSelector.cs](https://github.com/RGovernment/NoMorePotion/blob/main/Assets/JJH/Script/Monster/Main/AttackSelector.cs)를 따릅니다.
- **움직임 줄이기를 지원합니다.** 기기에서 애니메이션을 꺼 두면 카메라 이동과 흔들림을 뺍니다.

로컬에서 보려면 저장소 폴더에서 아래 명령을 실행하고 `http://localhost:8000`을 엽니다.

```bash
python -m http.server 8000
```

## 사용한 라이브러리와 글꼴

- [Three.js](https://threejs.org/) (MIT)
- Gasoek One, IBM Plex Sans KR, IBM Plex Mono (SIL Open Font License 1.1)
