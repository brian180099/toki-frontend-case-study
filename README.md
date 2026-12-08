# TOKI 프런트엔드 트러블슈팅 — 업로드가 끝나도 분석은 끝나지 않았다

김재웅 · HUFS 멋쟁이사자처럼 14기 팀 프로젝트 · React, TypeScript, TanStack Query

TOKI는 팀원이 선택한 ChatGPT 업무 대화를 분석해 재작업이 생긴 이유를 돌아보고, 개선 프롬프트를 다음 업무에 활용할 수 있게 돕는 서비스다. 나는 팀원과 팀장의 화면을 구축하고 백엔드 API를 연결했다. 통합 과정에서 발견한 문제 세 가지를 수정 전후로 정리했다. [프런트엔드 구현 PR](https://github.com/likelion-1team/FE/pull/1)

## 서비스 화면과 데모

**[TOKI 데모 체험하기](https://likelion-1team-fe.vercel.app/demo)** · 로그인 없이 샘플 대화를 불러와 분석 결과와 피드백을 확인할 수 있습니다. 아래 화면과 대시보드 수치는 데모용 샘플입니다.

![TOKI 팀 성과 대시보드. 성공 업무당 토큰, 본인 확인 성공률, 오류 수정 재작업률과 주간 추이를 보여준다.](assets/screenshots/team-dashboard.png)

<details>
<summary>분석 결과와 피드백 화면 보기</summary>

**분석 결과** · 일부 대화만 분석됐을 때 성공·실패 건수와 실패 이유를 표시합니다.

![TOKI 부분 완료 화면. 선택한 대화 두 건 중 한 건은 성공하고 한 건은 시간 초과로 실패했다.](assets/screenshots/analysis-partial.png)

**프롬프트 피드백** · 기존 프롬프트와 개선안, 문제의 근거가 된 대화 내용을 함께 보여줍니다.

![TOKI 피드백 상세 화면. 개선 전후 프롬프트와 문제가 발생한 대화가 강조되어 있다.](assets/screenshots/prompt-feedback.png)

</details>

## 프로젝트 소스

- **FE (`fe/`)** — React·TypeScript 프런트엔드. [개인 포크의 `main`](https://github.com/brian180099/TOKI-FE/tree/main) · [팀 원본](https://github.com/likelion-1team/FE)
- **BE (`be/`)** — Spring Boot 백엔드. [개인 포크의 `main`](https://github.com/brian180099/TOKI-BE/tree/main) · [팀 원본](https://github.com/likelion-1team/BE)
- **OpenAI 실측 토큰 비교 화면** — [FE 시연 브랜치](https://github.com/brian180099/TOKI-FE/tree/codex/cost-roi-demo)에서 볼 수 있습니다. 비교 API는 BE `main`에 포함됩니다.

두 폴더는 팀 개발 이력을 보존하는 개인 포크에 연결되어 있습니다. 이 저장소와 FE·BE 소스를 함께 받으려면 아래 명령을 실행하세요.

```sh
git clone --recurse-submodules https://github.com/brian180099/toki-frontend-case-study.git
```

## 1. 업로드와 분석 완료를 구분했다

**AS-IS** · 분석 API가 바뀌면서 업로드 상태의 `CONSUMED`는 후보 대화 선택이 확정됐다는 뜻으로 쓰였다. 이 값을 분석 완료로 보여주면 아직 처리 중인 대화도 완료처럼 보인다. 여러 대화를 한 번에 분석할 때 일부만 실패하면 어떤 피드백을 열 수 있는지도 알기 어려웠다.

**TO-BE** · 분석 접수 응답에서 받은 `analysisId`를 결과 화면 주소에 넣고, 서버가 알려주는 간격으로 해당 실행만 조회했다. 성공·부분 성공·실패 상태에서는 주기 조회를 멈춘다. 부분 성공이면 피드백을 열 수 있게 하고 실패한 대화에는 이유를 표시했다. 요청이 시간 초과되면 같은 본문과 멱등 키를 재사용하고, 선택을 바꾼 경우에는 새 키를 사용했다.

**검증** · Playwright에서 부분 성공 시 조회가 멈추고 실패 항목이 표시되는지, 응답을 받지 못해 재시도할 때 같은 키를 보내는지 확인했다. 실계정으로는 파일 업로드와 분석 접수까지 확인했다. 해당 실행은 `MODEL_NOT_CONFIGURED`로 종료됐고, 화면은 관리자 문의 안내를 표시했다. [API 변경 PR](https://github.com/likelion-1team/FE/pull/3) · [실계정 검증 기록](https://github.com/likelion-1team/FE/blob/3741352913dcce0da2622e54ac22b6760c989e82/docs/API-INTEGRATION.md)

## 2. 재작업 이유의 기본값이 팀 지표에 들어가는 문제를 고쳤다

**AS-IS** · 피드백 화면에서 사용자가 이유를 고르기 전에 ‘오류 수정’이 선택돼 있었다. 그대로 저장하면 추가 요구사항이나 표현 수정처럼 이유가 다른 작업도 오류 수정으로 기록될 수 있었다. AI가 대화에서 추정한 이유와 사용자가 직접 확인한 이유도 화면에서 구분할 필요가 있었다.

**TO-BE** · 확인된 값이 없을 때는 ‘구분할 수 없음’을 기본값으로 두고, AI 추정과 사용자 확인을 별도로 표시했다. 결과나 이유를 저장한 뒤에는 대시보드 데이터 캐시를 무효화해 서버 집계를 다시 조회했다.

**검증** · 집계 연동은 로컬 Spring API와 MySQL에 6명·24개 분석 항목을 준비해 검증했다. 브라우저에서 결과와 재작업 이유를 저장하고, 팀 대시보드에서 시드의 기대값인 업무 성공률 75%와 오류 수정 재작업률 25%를 확인했다. 분석에는 합성 AI 응답을 사용했다. [통합 검증 기록](https://github.com/likelion-1team/FE/pull/7) · [기본값 수정 PR](https://github.com/likelion-1team/FE/pull/8)

## 3. 목표 수정이 충돌하면 최신 값을 확인한 뒤 다시 편집하게 했다

**AS-IS** · 두 사람이 같은 팀 목표를 열어둔 상태에서 한 사람이 먼저 저장하면, 다른 사람이 보낸 이전 버전 요청은 서버에서 거절된다. 이때 프런트가 최신 버전만 받아 기존 입력의 저장을 다시 허용하면, 두 번째 사용자가 상대방의 변경 내용을 보지 못한 채 덮어쓸 수 있었다.

**TO-BE** · 저장 요청에 서버에서 조회한 버전을 `expectedVersion`으로 보냈다. 서버가 `409 VERSION_CONFLICT`를 반환하면 최신 값을 다시 조회하고 저장 버튼을 잠갔다. 사용자가 편집을 닫고 최신 목표를 확인한 뒤 새로 편집하면 그 버전을 기준으로 요청한다.

**검증** · Playwright에서 버전 1 요청에 409를 반환하도록 구성했다. 저장 버튼이 비활성화되고, 최신 값을 확인해 다시 편집한 뒤에야 버전 2로 저장되는 것을 확인했다. 이 변경을 포함한 PR에서 단위·컴포넌트 테스트 42개와 Playwright 테스트 45개가 통과했다. [변경 PR](https://github.com/likelion-1team/FE/pull/8) · [충돌 재현 테스트](https://github.com/likelion-1team/FE/blob/3741352913dcce0da2622e54ac22b6760c989e82/e2e/user-workflow.spec.ts#L31)

이 작업 이후에는 API 응답을 화면에 연결할 때 먼저 **각 상태에서 사용자가 무엇을 확실히 알 수 있고, 다음에 어떤 행동을 할 수 있는지**를 정리한다. 부분 성공이나 동시 수정처럼 정상 경로를 벗어나는 경우를 브라우저 테스트에 남기면, 백엔드 계약이 바뀌어도 화면이 같은 의미를 전달하는지 확인할 수 있다.
