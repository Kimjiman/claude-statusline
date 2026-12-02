# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 무엇인가

Claude Code 상태 표시줄 스크립트(`statusline.cjs`)와 설치 스크립트(`install.js`). 의존성·빌드·린트·테스트가 없고 Node 내장 모듈만 쓴다. 사용자용 설명은 `README.md`에 있다.

## 명령

```sh
node --check statusline.cjs                      # 문법 확인
node install.js --scope all                      # ~/.claude 에 설치(다시 실행하면 갱신)
node install.js --scope project <프로젝트 경로>   # <프로젝트>/.claude 에 설치
node install.js --uninstall --scope all          # 제거
```

수동 실행은 Claude Code가 넘기는 JSON을 표준 입력으로 준다. 터미널 크기는 `COLUMNS`·`LINES`, Codex 폴더는 `CODEX_HOME`으로 바꿔 볼 수 있다.

```sh
echo '{"workspace":{"project_dir":"C:/git-repo/claude-statusline"},"model":{"id":"claude-opus-5-5"},"effort":{"level":"medium"}}' \
  | LINES=20 node statusline.cjs | sed 's/\x1b\[[0-9;]*m//g'
```

## 꼭 알아야 할 것

- **설치본은 복사본이다.** 설정(`statusLine.command`)은 저장소 파일이 아니라 `~/.claude/statusline.cjs`나 `<프로젝트>/.claude/statusline.cjs`를 가리킨다. `statusline.cjs`를 고친 뒤에는 설치된 범위마다 `node install.js --scope ...`를 다시 실행해야 반영된다. 이 저장소 자체에도 project 범위로 설치돼 있다(`.claude/`, 커밋 안 됨).
- **캐시는 스크립트 옆에 생긴다**(`statusline-cache.json`, `__dirname` 기준). 시험할 때 저장소 파일을 그대로 실행하면 저장소의 캐시를 읽고 쓰므로, 임시 폴더에 `statusline.cjs`를 복사해 실행하고 경우마다 캐시를 지운다. 캐시 때문에 방금 바꾼 입력이 반영되지 않은 것처럼 보일 수 있다.
- **2초마다, 열린 세션마다 실행된다**(`refreshInterval: 2`). 여러 세션이 캐시 파일 하나를 같이 쓰므로 세션·프로젝트마다 값이 다른 항목은 키로 구분해 저장한다(예: `git`은 프로젝트 경로별). 매번 도는 경로에 파일 전체 읽기나 외부 명령 호출을 넣지 않는다. 큰 파일은 `tailLines`로 끝부분만 읽는다.
- **README는 CRLF, 나머지는 LF**다. 스크립트로 README를 고칠 때 줄바꿈을 유지한다.

## 구조

`statusline.cjs`는 표준 입력을 다 읽은 뒤 줄을 조립해 한 번 출력한다: `headerLine`(프로젝트·git) + `claudeBlock` + `codexBlock`.

- **표시 모드 3단계**: 기본(여러 줄 블록) → 3줄(`isCompact`: 폭 80칸 미만 또는 높이 25줄 미만) → 1줄(`isTiny`: 높이 15줄 미만). 각 블록 함수가 `compact` 인자(`false`/`true`/`'tiny'`)를 받아 모드별 출력을 직접 만든다. 표시 항목을 추가하면 세 모드 모두에서 어떻게 보일지 정해야 한다.
- **Claude 값의 출처**: 표준 입력 JSON(`model`, `effort`, `context_window`, `rate_limits`, `cost`, `version`). `rate_limits`는 세션 시작 직후에 없어서 마지막 값을 캐시해 쓴다. `current_usage`가 없을 때만 대화 기록(`transcript_path`) 끝 2MB에서 사용량을 찾는다.
- **Codex 값의 출처**: Claude Code가 주지 않으므로 `~/.codex/sessions/YYYY/MM/DD/*.jsonl`을 직접 읽는다. 이어서 연 세션은 처음 시작한 날짜 폴더의 파일에 계속 기록되므로 폴더 날짜가 아니라 수정 시각으로 최근 세션을 고른다(`recentCodexSessions`, 전체 탐색은 30초마다). 최근 7일(`CODEX_IDLE_DAYS`) 안에 수정된 세션이 없으면 Codex 블록 전체를 숨긴다.
- **버전 확인**은 분리된 백그라운드 프로세스가 한다(`refreshVersions`: 설치 버전 10분, npm 최신 버전 6시간 주기). 상태 표시줄 출력은 캐시된 값만 쓴다.

`install.js`는 스크립트를 설치 폴더로 복사하고 설정 파일에 `statusLine`을 합친다(기존 설정 유지, 쓰기 전 `.bak` 백업). 예전 버전이 넣었던 Codex 자동 업데이트 훅(`codex-auto-update.cjs`)은 없앴고, 남아 있으면 설치·제거 때 지운다(`LEGACY`, `withoutOurHook`).

## 확인된 한계 (다시 조사하지 않아도 되는 것)

- 상태 표시줄 입력의 `rate_limits`에는 `five_hour`·`seven_day`(·`spend_limit`)만 있고 모델별 주간 한도는 없다.
- 입력에 advisor 정보는 없다. 대화 기록의 응답 줄에 `advisorModel`이 남지만 문서에 없는 항목이고 설정값일 뿐 실시간 사용 여부가 아니라서 표시하지 않기로 했다.
- Windows에서 `codex.exe` 프로세스 이름으로는 CLI 실행 여부를 판단할 수 없다(VS Code 확장·데스크톱 앱이 같은 이름을 쓴다).

## 커밋

한국어 한 줄 요약으로 `main`에 직접 커밋한다. 공개 저장소다.
