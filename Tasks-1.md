## Завдання 1: Розклад викладача в адмін-панелі

### Опис проблеми

Зараз при кліку на іконку календаря в таблиці викладачів (`TeachersTable`) адмін переходить на сторінку розкладу поза адмін-панеллю — `NavigationPanel` зникає і адмін втрачає контекст.

**Щоб побачити проблему:**
1. Залогінитися як адмін
2. Перейти в **Адміністратор → Викладачі**
3. Натиснути іконку календаря 📅 у колонці **Дії** для будь-якого викладача
4. Переконатися що панель навігації (Пари, Розклад, Управління посиланнями...) зникає

### Що треба зробити

#### 1. Додати константу в `constants/links.js`:
```js
export const TEACHER_SCHEDULE_ADMIN_LINK = '/admin/teachers/:teacherId/schedule';
```

#### 2. Змінити посилання в `TeachersTable.jsx`:
```jsx
// було
<Link to={`${SCHEDULE_FOR_LINK}?teacher=${teacher.id}`}>
// стало
<Link to={`/admin/teachers/${teacher.id}/schedule`}>
```

#### 3. Створити компонент `TeacherScheduleAdminPage.jsx`:

Компонент повинен:
- читати `teacherId` з URL params (`useParams`)
- завантажити дані викладача по `teacherId` для відображення імені в breadcrumbs
- рендерити breadcrumbs: `Викладачі > {Прізвище Ім'я викладача}`, де "Викладачі" — посилання на `TEACHER_LIST_LINK`
- рендерити існуючий `GroupSchedulePage` передаючи `?teacher=${teacherId}`

**Приклад breadcrumbs:**
```jsx
<div className="breadcrumbs">
    <Link to={TEACHER_LIST_LINK}>Викладачі</Link>
    <span> > </span>
    <span>{teacher.surname} {teacher.name}</span>
</div>
```

#### 4. Додати роут в `AdminRouter.js`:
```jsx
<AdminRoute path={TEACHER_SCHEDULE_ADMIN_LINK} component={TeacherScheduleAdminPage} />
```
> ⚠️ Цей роут треба додати **перед** роутом `TEACHER_LIST_LINK` — інакше react-router може його не матчити.

### Архітектурне рішення

Компонент `TeacherScheduleAdminPage` використовує існуючий `GroupSchedulePage` — це свідоме рішення. Завдяки цьому будь-які зміни у відображенні розкладу автоматично застосовуються і для викладача і для адміна без необхідності синхронізувати два окремих компоненти.

### Результат

Адмін бачить розклад викладача всередині адмін-панелі з breadcrumbs `Викладачі > Ім'я викладача` і може клікнути назад щоб повернутися до таблиці викладачів.

---

## Завдання 2: Відображення дат для короткого семестру в розкладі викладача

### Опис проблеми

Викладач може бути задіяний в кількох семестрах одночасно. Один з них може бути коротким (сесія — ≤ 28 днів). Зараз пари короткого семестру відображаються як звичайні — без прив'язки до конкретних дат, хоча сесія прив'язана до конкретних дат, а не до абстрактного непарного/парного тижня.

**Щоб побачити проблему:**
1. Залогінитися і перейти на розклад викладача який задіяний в кількох семестрах
2. Переконатися що пари короткого семестру (позначені кольоровою лінією зліва) не мають конкретних дат

### Контекст

- Якщо викладач задіяний в кількох семестрах — всі картки отримують `semesterColor` (кожен семестр має свій колір)
- `semesterDates !== null` — маркер що картка належить до **короткого** семестру
- Короткий семестр визначається функцією `isShortSemester` в `CalendarSchedule.js` (≤ 28 днів)
- Функція `generateCalendarDays` в `CalendarSchedule.js` генерує список дат для семестру

### Що треба зробити

#### 1. Експортувати `generateCalendarDays` з `CalendarSchedule.js`:
```js
// було
const generateCalendarDays = ...
// стало
export const generateCalendarDays = ...
```

#### 2. Змінити `mergeCards` в `mergeTeacherSchedules.js`:

Додати `semesterDates` до карток короткого семестру:
```js
const semesterDates = isShortSemester(semester.startDay, semester.endDay)
    ? generateCalendarDays(semester.startDay, semester.endDay)
    : null;

const coloredCards = cards.map(c => ({
    ...c,
    semesterColor: isSingleSemester ? null : color,
    semesterDates,
}));
```

#### 3. Змінити `renderTeacherClassCell` в `renderScheduleTable.js`:

Передати `dayName` в `TeacherTemporaryCardCell`:
```jsx
// було
<TeacherTemporaryCardCell cards={cards?.cards} />
// стало
<TeacherTemporaryCardCell cards={cards?.cards} day={dayName} />
```

#### 4. Змінити `TeacherTemporaryCardCell.jsx`:

Додати хелпер функцію:
```jsx
const getDatesForDay = (semesterDates, dayName) => {
    if (!semesterDates) return null;
    return semesterDates
        .filter(d => d.dayName === dayName)
        .map(d => d.dateFormatted);
};
```

І в рендері клітинки відображати дати якщо вони є:
```jsx
const dates = getDatesForDay(card.semesterDates, day);
{dates && dates.map(date => (
    <span key={date} className="lesson-date">{date}</span>
))}
```

#### 5. Додати стилі в `renderScheduleTable.scss`:
```scss
.lesson-date {
    display: block;
    font-size: 0.8em;
    color: $gray;
    margin-top: 2px;
}
```

### Результат

В клітинках пар короткого семестру відображаються конкретні дати коли ця пара відбудеться, наприклад `15.04`, `22.04`.