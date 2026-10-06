---
cssclasses:
  - tasks-wide
---
# 🗂 할 일 대시보드

%% Tasks 8.4 이상 + CSS 스니펫 tasks-pretty 필요. JavaScript 설정 없이 동작하는 버전 %%

## 📋 마감별 카드

### 🔴 지난 마감

```tasks
not done
due before today
sort by priority
sort by due
hide created date
hide toolbar
hide task count
```

### 📌 오늘

```tasks
not done
due today
sort by priority
hide created date
hide toolbar
hide task count
```

### 📅 예정

```tasks
not done
due after today
sort by due
sort by priority
hide created date
hide toolbar
hide task count
```

### 🗂 마감일 없음

```tasks
not done
no due date
sort by priority
hide created date
hide toolbar
hide task count
```

## 🧭 상태별 칸반

%% 진행중은 - [/] 로 표시. 완료 컬럼에는 이번 주에 끝낸 일만 나옴.
   view columns 와 group by 를 같은 항목으로 두 번 써야 CSS가 한글 제목·순서로 바꿔 줌 %%

```tasks
(not done) OR (done in this week)
view columns by status.type
group by status.type
sort by priority
sort by due
hide start date
hide scheduled date
hide created date
show group count
```

## 🎯 우선순위 칸반 (드래그로 우선순위 변경)

```tasks
not done
view columns by priority
group by priority
sort by due
hide priority
hide start date
hide created date
show group count
```

## 📊 전체 할 일 테이블

> [!tasks-table] 마감 순 · 미완료
> ```tasks
> not done
> sort by due
> sort by priority
> hide start date
> hide created date
> hide recurrence rule
> ```