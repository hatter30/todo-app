# 포켓 할 일 (GitHub에 저장하는 할 일 웹앱)

PC와 아이폰 브라우저에서 같은 할 일을 보고 고치는 단일 HTML 웹앱.
GitHub Pages에 올려 쓰고, 아이폰은 Safari "홈 화면에 추가"로 사용한다.
처음에는 Logseq 그래프에 연동했으나 2026-12-30에 떼어냈다. Logseq 코드는 한 번 가져오는 기능에만 남아 있다.

## 원칙
- 파일은 `index.html` 하나. 빌드 도구, 프레임워크, 서버 없음. 외부 리소스는 Google Fonts(IBM Plex Sans KR)뿐.
- 토큰은 코드에 절대 넣지 않는다. 사용자가 설정 화면에서 입력하면 localStorage에만 저장. `tasks.json`에도 넣지 않는다.
- 탭 내용은 앱이 정하지 않는다. 탭 하나 = 사용자가 쓴 쿼리 하나(이름, 쿼리, 정렬, 묶기).
- Logseq 레포에는 절대 쓰지 않는다(GET만).
- UI 문구는 한국어, 짧은 평서문. 모바일(iOS Safari) 우선이되 PC에서도 불편 없게. safe-area 대응, 라이트/다크 토큰.

## 데이터
할 일 전용 비공개 레포의 `tasks.json` 하나.
```
{version:1, tabs:[{id,n,q,sort,group}], tasks:[{id,text,status,due,repeat,created,edited,done,kids:[…]}], imported}
```
- `status`는 NOW, LATER, DONE. 없으면 메모. 빈 값인 필드는 쓰지 않는다. 날짜는 로컬 YYYY-MM-DD.
- `repeat`는 `++1w` 꼴. `++` 원래 간격을 지키며 오늘 이후로(앱에서 정하는 반복은 모두 이것), `.+` 완료한 날부터, `+` 한 번만. 완료하면 날짜를 넘기고 LATER가 된다.
- 태그(`#태그`, `#[[띄어쓰기 태그]]`, 가져온 글의 `[[페이지]]`)와 우선순위(`[#A]`)는 `text`에 그대로 두고 읽을 때 뽑는다. 태그는 하위 항목이 물려받는다.

## 구조 (index.html 안의 script)
- `// CORE-START` ~ `// CORE-END`: DOM 없는 순수 함수.
  - `parseDoc`/`docText`: 형식이 다르면 `parseDoc`이 에러를 내고, 그러면 저장도 멈춘다(덮어쓰기 방지).
  - `applyOps(doc, ops)`: 변경을 적용한 새 문서. op는 `add`, `set`, `del`, `tab`, `tabdel`, `taborder`, `import`. JSON으로 저장되고, 두 번 적용해도 결과가 같아야 한다(응답을 못 받은 저장을 다시 보낼 수 있어서).
  - `indexDoc(doc)`: 화면과 쿼리용 납작한 목록. `parseQuery`, `matchQuery`.
  - `lsImport`, `lsTab`: Logseq 마크다운과 옛 탭 변환. id를 경로와 내용으로 정해서 여러 번 가져와도 겹치지 않는다.
- 그 아래: 저장소, GitHub API, 렌더링, 시트(빠른 추가 / 항목 동작 / 탭 편집), 이벤트.
- 항목 시트: 글자 편집, 하위 추가·삭제 표시는 `저장`을 누를 때 반영. 상태/예정일/반복 버튼을 누르면 이 변경도 같이 저장한다(`actOps`). 삭제는 두 번 눌러야 실행.

## 데이터 흐름
- `BASE`(GitHub에서 확인한 문서, IndexedDB `pocket`) + `PEND`(저장 못 한 op, localStorage `pocket.pend.v1`) = `DOC`(화면).
- 모든 변경은 `commit(ops)` 하나로: `PEND`에 넣고 바로 그린 뒤 `sync(true)`. 오프라인이거나 실패하면 `PEND`에 남아 다음에 저장된다.
- `sync`: `pull`(contents API, 1MB 초과면 blob) → `push`(PUT, 409/422면 새로 받아 `PEND`를 다시 적용, 3회까지). 한 번에 하나만 돈다.
- 자동 동기화: 시작할 때, 화면으로 돌아왔을 때(30초 지남), 다시 온라인일 때, 켜 둔 동안 1분마다.
- 설정(토큰, 레포, 현재 탭)은 localStorage `pocket.v1`. 옛 버전의 `lqtodo.v1`과 IndexedDB `lqtodo`는 가져오기에서만 읽는다.

## 쿼리 문법
단어, `#태그`, `is:now|later|open|done|task|note|repeat`, `marker:now,later`,
`due:today|tomorrow|overdue|week|+Nd|any|none|YYYY-MM-DD`,
`created:`, `edited:`, `done:`(`today|yesterday|7d|YYYY-MM-DD|any|none`), `from:7d`, `to:today`(만든 날짜), `pri:a`,
앞에 `-`면 제외, 대문자 `OR`로 그룹 구분. 따옴표로 공백 포함 값.

## 테스트
`python -m http.server 8765 --bind 127.0.0.1` 후 `http://127.0.0.1:8765/test.html`.
test.html이 index.html의 CORE 부분을 뽑아 검증한다. file://로 열면 동작하지 않는다.
전체 스크립트 문법 확인: script 부분을 app.js로 뽑아 `node --check app.js`.

## 다음 작업 후보
- [ ] 완료한 할 일이 많아지면 연도별 파일로 옮기기.
- [ ] 끌어서 순서 바꾸기, 하위 항목으로 옮기기.
