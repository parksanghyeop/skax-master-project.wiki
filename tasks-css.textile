/* =====================================================================
   tasks-pretty.css — Obsidian Tasks 쿼리 결과 꾸미기 (카드 · 칸반 · 테이블)
   - Tasks 8.4 이상 권장 (칸반 = view columns by …)
   - 테마 색 변수를 사용하므로 라이트/다크 모드 모두 자동 대응
   - ```tasks 쿼리 블록 결과에만 적용 (일반 노트 체크리스트는 그대로)

   보기 방식
   · 카드 리스트 : 기본 (아무것도 안 해도 적용)
   · 칸반 보드   : 쿼리에 view columns by … 추가
   · 테이블      : 쿼리를 > [!tasks-table] 콜아웃 안에 넣거나,
                   노트 속성에 cssclasses: tasks-table 추가 (노트 전체가 테이블)
   ===================================================================== */


/* ---------- 0. 조절용 변수: 취향대로 숫자만 바꾸세요 ---------- */
.block-language-tasks {
  --tq-radius: 10px;                               /* 카드 모서리 둥글기 */
  --tq-gap: 8px;                                   /* 카드 사이 간격 */
  --tq-pad: 10px 12px;                             /* 카드 안쪽 여백 */
  --tq-bar: 4px;                                   /* 왼쪽 우선순위 색띠 두께 */
  --tq-card-bg: var(--background-primary-alt);
  --tq-card-border: var(--background-modifier-border);
  --tq-chip-bg: var(--background-modifier-hover);
  --tq-muted: var(--text-muted);
  --tq-small: var(--font-ui-smaller);
  --checkbox-radius: 50%;                          /* 체크박스를 동그랗게 (네모가 좋으면 이 줄 삭제) */
}


/* ---------- 1. 리스트 → 카드 ---------- */
.block-language-tasks ul.plugin-tasks-query-result {
  padding-inline-start: 0 !important;
  margin: 6px 0 4px;
}

/* 모든 작업 줄: 체크박스 | 본문 을 가로 배치, 부가정보는 다음 줄로 */
.block-language-tasks li.plugin-tasks-list-item {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-start;
  column-gap: 10px;
  row-gap: 6px;
  list-style: none;
  text-indent: 0 !important;
  text-decoration: none !important;                /* 완료 시 줄 전체 취소선 → 설명에만 적용(아래 5번) */
}

/* 최상위 작업만 카드 모양 */
.block-language-tasks ul.plugin-tasks-query-result > li.plugin-tasks-list-item {
  margin: 0 0 var(--tq-gap) 0 !important;
  padding: var(--tq-pad) !important;
  background: var(--tq-card-bg);
  border: 1px solid var(--tq-card-border);
  border-inline-start: var(--tq-bar) solid var(--tq-accent, var(--tq-card-border));
  border-radius: var(--tq-radius);
  transition: box-shadow .15s ease, border-color .15s ease;
}
.block-language-tasks ul.plugin-tasks-query-result > li.plugin-tasks-list-item:hover {
  box-shadow: 0 2px 10px rgba(0, 0, 0, .08);
}

/* 체크박스 */
.block-language-tasks li.plugin-tasks-list-item > input.task-list-item-checkbox {
  flex: none;
  position: static;
  margin: 3px 0 0 0 !important;
}

/* 본문(설명 + 날짜 칩) */
.block-language-tasks li.plugin-tasks-list-item > .tasks-list-text {
  flex: 1 1 0;
  min-width: 0;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 5px 6px;
}

/* 작업 설명: 한 줄 통째로, 조금 굵게 */
.block-language-tasks .tasks-list-text > .task-description {
  flex: 1 0 100%;
  font-weight: 500;
  line-height: 1.45;
  word-break: keep-all;                            /* 한글 단어 중간에서 줄바꿈 안 함 */
  overflow-wrap: anywhere;
}


/* ---------- 2. 날짜·반복 등 메타정보를 알약(칩) 모양으로 ---------- */
.block-language-tasks .tasks-list-text > span:not(.task-description) > span {
  display: inline-flex;
  align-items: center;
  padding: 1px 8px;
  border-radius: 999px;
  background: var(--tq-chip-bg);
  color: var(--tq-muted);
  font-size: var(--tq-small);
  line-height: 1.7;
  white-space: nowrap;
}

/* 우선순위 이모지는 숨기고 왼쪽 색띠로 표현 (이모지도 보고 싶으면 이 블록 삭제) */
.block-language-tasks .tasks-list-text > .task-priority {
  display: none;
}

/* 태그: 작게 */
.block-language-tasks .task-description a.tag {
  font-size: var(--tq-small);
  vertical-align: 1px;
  white-space: nowrap;
}


/* ---------- 3. 우선순위 → 왼쪽 색띠 ---------- */
.block-language-tasks li[data-task-priority="highest"] { --tq-accent: var(--color-red); }
.block-language-tasks li[data-task-priority="high"]    { --tq-accent: var(--color-orange); }
.block-language-tasks li[data-task-priority="medium"]  { --tq-accent: var(--color-yellow); }
.block-language-tasks li[data-task-priority="low"]     { --tq-accent: var(--color-blue); }
.block-language-tasks li[data-task-priority="lowest"]  { --tq-accent: var(--color-cyan); }
/* normal(우선순위 없음)은 회색 띠 */


/* ---------- 4. 마감일 강조 (아직 안 끝난 작업만) ---------- */
/* 지난 마감: 빨간 칩 + 카드 붉은 기운 */
.block-language-tasks li[data-task-status-type="TODO"] > .tasks-list-text > .task-due[data-task-due^="past-"] > span,
.block-language-tasks li[data-task-status-type="IN_PROGRESS"] > .tasks-list-text > .task-due[data-task-due^="past-"] > span {
  background: rgba(var(--color-red-rgb), .16);
  color: var(--color-red);
  font-weight: 600;
}
.block-language-tasks ul.plugin-tasks-query-result > li[data-task-status-type="TODO"][data-task-due^="past-"],
.block-language-tasks ul.plugin-tasks-query-result > li[data-task-status-type="IN_PROGRESS"][data-task-due^="past-"] {
  background: rgba(var(--color-red-rgb), .06);
}

/* 오늘 마감: 강조색 칩 */
.block-language-tasks li[data-task-status-type="TODO"] > .tasks-list-text > .task-due[data-task-due="today"] > span,
.block-language-tasks li[data-task-status-type="IN_PROGRESS"] > .tasks-list-text > .task-due[data-task-due="today"] > span {
  background: var(--interactive-accent);
  color: var(--text-on-accent);
  font-weight: 600;
}

/* 1~3일 안에 마감: 주황 칩 */
.block-language-tasks li[data-task-status-type="TODO"] > .tasks-list-text > .task-due:is([data-task-due="future-1d"], [data-task-due="future-2d"], [data-task-due="future-3d"]) > span,
.block-language-tasks li[data-task-status-type="IN_PROGRESS"] > .tasks-list-text > .task-due:is([data-task-due="future-1d"], [data-task-due="future-2d"], [data-task-due="future-3d"]) > span {
  background: rgba(var(--color-orange-rgb), .16);
  color: var(--color-orange);
}

/* 오늘 예정(⏳)·시작(🛫): 연한 강조 */
.block-language-tasks li[data-task-status-type="TODO"] > .tasks-list-text > .task-scheduled[data-task-scheduled="today"] > span,
.block-language-tasks li[data-task-status-type="TODO"] > .tasks-list-text > .task-start[data-task-start="today"] > span {
  background: rgba(var(--color-blue-rgb), .14);
  color: var(--color-blue);
}


/* ---------- 5. 상태별 표시 ---------- */
/* 완료·취소: 흐리게 + 취소선 */
.block-language-tasks li:is([data-task-status-type="DONE"], [data-task-status-type="CANCELLED"]) > .tasks-list-text {
  opacity: .55;
}
.block-language-tasks li:is([data-task-status-type="DONE"], [data-task-status-type="CANCELLED"]) > .tasks-list-text > .task-description {
  text-decoration: line-through;
  font-weight: 400;
}

/* 진행중 / 보류 배지 */
.block-language-tasks li[data-task-status-type="IN_PROGRESS"] > .tasks-list-text > .task-description > span::before,
.block-language-tasks li[data-task-status-type="ON_HOLD"] > .tasks-list-text > .task-description > span::before {
  display: inline-block;
  margin-inline-end: 6px;
  padding: 0 7px;
  border-radius: 999px;
  font-size: var(--tq-small);
  font-weight: 600;
  line-height: 1.6;
  vertical-align: 1px;
}
.block-language-tasks li[data-task-status-type="IN_PROGRESS"] > .tasks-list-text > .task-description > span::before {
  content: "진행중";
  background: rgba(var(--color-green-rgb), .16);
  color: var(--color-green);
}
.block-language-tasks li[data-task-status-type="ON_HOLD"] > .tasks-list-text > .task-description > span::before {
  content: "보류";
  background: var(--tq-chip-bg);
  color: var(--tq-muted);
}


/* ---------- 6. 아랫줄: 출처 노트 링크 · 편집/연기 버튼 ---------- */
.block-language-tasks li.plugin-tasks-list-item > .task-extras {
  flex: 1 0 100%;
  box-sizing: border-box;
  min-width: 0;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 6px;
  padding-inline-start: calc(var(--checkbox-size, 16px) + 10px);
  font-size: var(--tq-small);
  color: var(--tq-muted);
}
.block-language-tasks li.plugin-tasks-list-item > .task-extras:empty {
  display: none;
}

/* 출처 링크: 괄호 없애고 흐린 텍스트로 */
.block-language-tasks .task-extras > .tasks-backlink {
  font-size: 0;                                    /* " ( … )" 괄호 숨김 */
  min-width: 0;
}
.block-language-tasks .task-extras > .tasks-backlink > a.internal-link {
  font-size: var(--tq-small);
  color: var(--tq-muted);
  text-decoration: none;
  overflow-wrap: anywhere;
}
.block-language-tasks .task-extras > .tasks-backlink > a.internal-link:not(.internal-link-short-mode)::before {
  content: "↳ ";
  opacity: .7;
}
.block-language-tasks .task-extras > .tasks-backlink > a.internal-link:hover {
  color: var(--text-accent);
}

/* 편집(📝)·연기(⏩) 버튼: 오른쪽 끝으로 보내고 평소엔 흐리게 */
.block-language-tasks .task-extras > :is(.tasks-edit, .tasks-postpone) {
  width: auto;
  height: auto;
  margin-left: 0;
  font-size: 14px;
  line-height: 1;
  opacity: .4;
  filter: grayscale(1);
  transition: opacity .15s ease, filter .15s ease;
}
.block-language-tasks .task-extras > .tasks-edit,
.block-language-tasks .task-extras > .tasks-backlink + .tasks-postpone {
  margin-inline-start: auto;
}
.block-language-tasks li.plugin-tasks-list-item:hover > .task-extras > :is(.tasks-edit, .tasks-postpone) {
  opacity: 1;
  filter: none;
}


/* ---------- 7. show tree 사용 시 하위 작업 ---------- */
.block-language-tasks li.plugin-tasks-list-item > ul {
  flex: 1 0 100%;
  margin: 2px 0 0 0;
  padding-inline-start: 6px !important;
  border-inline-start: 2px solid var(--background-modifier-border);
}
.block-language-tasks li.plugin-tasks-list-item li.plugin-tasks-list-item {
  margin: 6px 0 0 0 !important;
  padding: 0 0 0 6px !important;
  background: none;
  border: none;
  box-shadow: none;
}


/* ---------- 8. 그룹 제목 (group by …) ---------- */
.block-language-tasks .tasks-group-heading {
  display: flex;
  align-items: center;
  gap: 8px;
  margin: 18px 0 8px;
  padding-bottom: 4px;
  border-bottom: 1px solid var(--background-modifier-border);
  color: var(--text-normal);
  font-size: var(--font-ui-small);
  font-weight: 700;
  letter-spacing: .02em;
}
.block-language-tasks h4.tasks-group-heading::before {
  content: "";
  width: 4px;
  height: 1em;
  border-radius: 2px;
  background: var(--interactive-accent);
}
.block-language-tasks :is(h5, h6).tasks-group-heading {
  margin: 12px 0 6px;
  border-bottom-style: dashed;
  color: var(--tq-muted);
}
.block-language-tasks .tasks-group-heading p {
  margin: 0;
}
.block-language-tasks .tasks-group-heading:first-child,
.block-language-tasks .plugin-tasks-toolbar + .tasks-group-heading {
  margin-top: 12px;
}


/* ---------- 9. 칸반 보드 (view columns by …, Tasks 8.4+) ---------- */
.block-language-tasks .tasks-columns {
  --tq-card-bg: var(--background-primary);         /* 컬럼 배경과 구분되도록 카드는 한 톤 밝게 */
  gap: 12px;
  padding: 6px 2px 10px;
  scroll-snap-type: x proximity;                   /* 모바일 가로 스와이프 시 컬럼 단위로 착 붙음 */
}
.block-language-tasks .tasks-columns-column {
  padding: 0 8px 8px;
  border-radius: var(--tq-radius);
  scroll-snap-align: start;
}
.block-language-tasks .tasks-columns-column > .tasks-group-heading {
  margin: 10px 2px 10px;
}
.block-language-tasks .tasks-columns-column ul.plugin-tasks-query-result > li.plugin-tasks-list-item {
  padding: 9px 10px !important;
}
.block-language-tasks .tasks-columns-column ul.plugin-tasks-query-result > li.plugin-tasks-list-item:active {
  cursor: grabbing;
  box-shadow: 0 4px 14px rgba(0, 0, 0, .14);
}
/* 드래그 중 놓을 수 있는 컬럼 강조 */
.block-language-tasks .tasks-columns-column.tasks-columns-column-current-drop-target {
  box-shadow: 0 0 0 2px var(--interactive-accent);
}
/* 휴대폰에서는 컬럼을 조금 좁게 */
@media (max-width: 600px) {
  .block-language-tasks .tasks-columns-column {
    flex-basis: 15.5rem;
    min-width: 15.5rem;
    max-width: 15.5rem;
  }
}


/* ---------- 10. 작업 개수 표시 ---------- */
.block-language-tasks .tasks-count {
  padding-left: 0;
  margin-top: 4px;
  text-align: right;
  font-size: var(--tq-small);
  color: var(--text-faint);
}


/* =====================================================================
   11. 테이블 모드
   켜는 법 ①  > [!tasks-table] 제목      ← 콜아웃 안에 ```tasks 블록을 넣음 (블록별)
          ②  노트 속성 cssclasses: tasks-table  (그 노트의 모든 리스트형 쿼리)
   - 칸반(view columns by …)은 테이블로 바뀌지 않음
   - 열: 체크 | 할 일 | 우선순위 | 시작 | 예정 | 마감 | 노트 | 편집 | 연기
   - 쿼리에서 hide start date 등으로 숨긴 열은 자동으로 접힘
   - 반복·생성일·완료일·취소일 등은 테이블에서 표시하지 않음
   ===================================================================== */
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks {
  --tt-check: 34px;
  --tt-desc: minmax(11em, 1fr);
  --tt-prio: 5.2em;
  --tt-start: 8.6em;
  --tt-sched: 8.6em;
  --tt-due: 8.6em;
  --tt-note: minmax(6em, 11em);
  --tt-act: 2.2em;
  --tt-act2: 2.2em;
  --tt-head-h: 34px;
}

/* 표 틀 */
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result {
  display: grid;
  grid-template-columns:
    [check] var(--tt-check) [desc] var(--tt-desc) [prio] var(--tt-prio)
    [start] var(--tt-start) [sched] var(--tt-sched) [due] var(--tt-due)
    [note] var(--tt-note) [act] var(--tt-act) [act2] var(--tt-act2) [end];
  overflow-x: auto;                                /* 휴대폰에서는 좌우 스크롤 */
  border: 1px solid var(--tq-card-border);
  border-radius: var(--tq-radius);
  background: var(--background-primary);
}

/* 쿼리에서 숨긴 열 접기 */
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result.tasks-layout-hide-priority        { --tt-prio: 0px; }
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result.tasks-layout-hide-startDate       { --tt-start: 0px; }
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result.tasks-layout-hide-scheduledDate   { --tt-sched: 0px; }
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result.tasks-layout-hide-dueDate         { --tt-due: 0px; }
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result.tasks-layout-hide-backlinks       { --tt-note: 0px; }
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result.tasks-layout-hide-edit-button     { --tt-act: 0px; }
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result.tasks-layout-hide-postpone-button { --tt-act2: 0px; }

/* 행 */
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li.plugin-tasks-list-item {
  display: grid;
  grid-column: 1 / -1;
  grid-template-columns: subgrid;
  align-items: center;
  gap: 0;
  margin: 0 !important;
  padding: 0 !important;
  background: none;
  border: none;
  border-bottom: 1px solid var(--tq-card-border);
  border-radius: 0;
  box-shadow: none;
}
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li.plugin-tasks-list-item:last-child {
  border-bottom: none;
}
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li.plugin-tasks-list-item:hover {
  background-color: var(--background-modifier-hover);
  box-shadow: none;
}

/* 본문·부가정보 묶음을 풀어서 각 항목을 칸에 배치 */
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li > :is(.tasks-list-text, .task-extras) {
  display: contents;
}

/* 칸 공통 */
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li > .tasks-list-text > span,
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li > .task-extras > * {
  grid-row: 1;
  display: flex;
  align-items: center;
  min-width: 0;
  overflow: hidden;
  padding: 7px 8px;
  margin: 0;
}
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li > input.task-list-item-checkbox {
  grid-row: 1;
  grid-column: check;
  justify-self: center;
  align-self: center;
  margin: 0 !important;
}

/* 열 배치 */
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li > .tasks-list-text > .task-description {
  grid-column: desc;
  display: block;
  padding-inline-start: 2px;
}
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li > .tasks-list-text > .task-priority  { grid-column: prio; }
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li > .tasks-list-text > .task-start     { grid-column: start; }
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li > .tasks-list-text > .task-scheduled { grid-column: sched; }
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li > .tasks-list-text > .task-due       { grid-column: due; }
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li > .task-extras > .tasks-backlink    { grid-column: note; }
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li > .task-extras > .tasks-edit        { grid-column: act;  justify-content: center; padding: 7px 0; }
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li > .task-extras > .tasks-postpone    { grid-column: act2; justify-content: center; padding: 7px 0; }

/* 테이블에 넣지 않는 항목 */
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li > .tasks-list-text > :is(.task-recurring, .task-created, .task-done, .task-cancelled, .task-id, .task-dependsOn, .task-onCompletion, .task-block-link),
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li > .task-extras > .tasks-urgency {
  display: none;
}

/* 노트 링크: 한 줄로 자르기 */
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li > .task-extras > .tasks-backlink > a.internal-link {
  display: block;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li > .task-extras > .tasks-backlink > a.internal-link::before {
  content: none;
}

/* 우선순위: 이모지 대신 글자 배지 */
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li > .tasks-list-text > .task-priority > span {
  font-size: 0;
  padding: 0;
  background: none;
}
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li > .tasks-list-text > .task-priority > span::after {
  padding: 1px 9px;
  border-radius: 999px;
  font-size: var(--tq-small);
  font-weight: 600;
  line-height: 1.7;
}
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks .task-priority[data-task-priority="highest"] > span::after { content: "최상"; color: var(--color-red);    background: rgba(var(--color-red-rgb), .14); }
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks .task-priority[data-task-priority="high"]    > span::after { content: "높음"; color: var(--color-orange); background: rgba(var(--color-orange-rgb), .14); }
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks .task-priority[data-task-priority="medium"]  > span::after { content: "보통"; color: var(--text-normal);  background: rgba(var(--color-yellow-rgb), .28); }
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks .task-priority[data-task-priority="low"]     > span::after { content: "낮음"; color: var(--color-blue);   background: rgba(var(--color-blue-rgb), .12); }
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks .task-priority[data-task-priority="lowest"]  > span::after { content: "최하"; color: var(--tq-muted);    background: var(--tq-chip-bg); }

/* 완료·취소 행 흐리게 */
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li:is([data-task-status-type="DONE"], [data-task-status-type="CANCELLED"]) > .tasks-list-text > span {
  opacity: .55;
}

/* show tree 사용 시 하위 작업은 표 아래쪽 전체 폭으로 */
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li > ul {
  grid-column: desc / end;
  margin: 0 8px 8px 0;
}

/* --- 머리글 행: 첫 번째 행 위에 표시 --- */
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li.plugin-tasks-list-item:first-child {
  background-image:
    linear-gradient(var(--tq-card-border), var(--tq-card-border)),
    linear-gradient(var(--background-secondary), var(--background-secondary));
  background-size: 100% 1px, 100% var(--tt-head-h);
  background-position: 0 calc(var(--tt-head-h) - 1px), 0 0;
  background-repeat: no-repeat;
}
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li:first-child > input.task-list-item-checkbox,
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li:first-child > .tasks-list-text > span,
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li:first-child > .task-extras > * {
  grid-row: 2;
}
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li:first-child::before,
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li:first-child::after,
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li:first-child > .tasks-list-text::before,
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li:first-child > .tasks-list-text::after,
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li:first-child > .task-extras::before,
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li:first-child > .task-extras::after {
  grid-row: 1;
  display: flex;
  align-items: center;
  box-sizing: border-box;
  height: var(--tt-head-h);
  padding: 0 8px;
  overflow: hidden;
  white-space: nowrap;
  font-size: var(--tq-small);
  font-weight: 600;
  color: var(--tq-muted);
}
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li:first-child::before                   { content: "할 일";    grid-column: desc; padding-inline-start: 2px; }
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li:first-child::after                    { content: "우선순위"; grid-column: prio; }
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li:first-child > .tasks-list-text::before { content: "시작";     grid-column: start; }
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li:first-child > .tasks-list-text::after  { content: "예정";     grid-column: sched; }
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li:first-child > .task-extras::before     { content: "마감";     grid-column: due; }
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.plugin-tasks-query-result > li:first-child > .task-extras::after      { content: "노트";     grid-column: note; }

/* 숨긴 열의 머리글도 숨김 */
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.tasks-layout-hide-priority      > li:first-child::after,
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.tasks-layout-hide-startDate     > li:first-child > .tasks-list-text::before,
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.tasks-layout-hide-scheduledDate > li:first-child > .tasks-list-text::after,
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.tasks-layout-hide-dueDate       > li:first-child > .task-extras::before,
:is(.tasks-table, .callout[data-callout="tasks-table"]) .block-language-tasks :not(.tasks-columns-column, li) > ul.tasks-layout-hide-backlinks     > li:first-child > .task-extras::after {
  display: none;
}

/* --- 테이블용 콜아웃 [!tasks-table]: 테두리 없이 제목만 --- */
.callout[data-callout="tasks-table"] {
  --callout-color: var(--color-blue-rgb);
  --callout-icon: lucide-table;
  padding: 0;
  background: transparent;
  border: none;
  mix-blend-mode: normal;
}
.callout[data-callout="tasks-table"] > .callout-title {
  padding: 2px 2px 8px;
}
.callout[data-callout="tasks-table"] > .callout-content {
  padding: 0;
}