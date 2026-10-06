# 🗂 할 일 대시보드

%% 필요: Tasks 8.4 이상 + CSS 스니펫 tasks-pretty 켜기 %%

## 📋 마감별 카드

```tasks
not done
group by function \
    const d = task.due.moment; \
    return \
        (!d)                        ? '%%4%% 🗂 마감일 없음' : \
        d.isBefore(moment(), 'day') ? '%%1%% 🔴 지난 마감' : \
        d.isSame(moment(), 'day')   ? '%%2%% 📌 오늘' : \
        '%%3%% 📅 예정';
sort by priority
sort by due
hide created date
show group count
```

## 🧭 상태별 칸반

%% 진행중은 - [/] 로 표시. 완료 컬럼에는 이번 주에 끝낸 일만 나옴 %%

```tasks
(not done) OR (done in this week)
view columns by function \
    const t = task.status.type; \
    return \
        t === 'TODO'        ? '%%1%% 📋 할 일' : \
        t === 'IN_PROGRESS' ? '%%2%% 🔨 진행중' : \
        t === 'ON_HOLD'     ? '%%3%% ⏸ 보류' : \
        '%%4%% ✅ 완료';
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