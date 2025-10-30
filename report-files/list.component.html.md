# Документация: list.component.html

## Расположение файла

```
src/app/pages/report/list/list.component.html
```

## Назначение

HTML шаблон для `ListComponent` - отображает список отчётов в виде сортируемой Material таблицы с колонками: ID, название, тип, количество интервью, статус, дата создания и действия.

## Размер и структура

- **Размер:** 63 строки
- **Тип:** Angular Template (HTML)
- **Основные элементы:**
  - Кнопка создания отчёта
  - Material Table с 7 колонками
  - Сортировка по всем колонкам кроме actions
  - Action buttons для каждой строки
  - Кликабельные строки для навигации

## Полный код с объяснениями

### Раздел действий страницы

```html
<div class="page-actions">
  <button class="btn btn-primary" [routerLink]="['/report/create']">Создать</button>
</div>
```

**Структура:**

**page-actions:**
- Контейнер для действий на уровне страницы
- CSS класс для позиционирования (обычно справа вверху)

**Кнопка "Создать":**
```html
<button class="btn btn-primary" [routerLink]="['/report/create']">
```
- `class="btn btn-primary"` - Bootstrap-like стилизация
- `[routerLink]` - директива Angular Router для навигации
- `['/report/create']` - массив сегментов URL
- Результат: `/report/create` → WizardComponent

**Property binding syntax:**
```html
[routerLink]="['/report/create']"
```
- `[property]` - one-way data binding (component → template)
- Значение - TypeScript выражение

**Альтернативы:**
```html
<!-- String syntax (для простых путей): -->
<button routerLink="/report/create">Создать</button>

<!-- Программная навигация в компоненте: -->
<button (click)="onCreate()">Создать</button>
// onCreate() { this.router.navigate(['/report/create']); }
```

### Обёртка таблицы

```html
<div class="table-wrap">
  <table mat-table [dataSource]="dataSource" matSort class="mat-elevation-z1 full-width">
```

**table-wrap:**
- Контейнер для управления overflow, padding, margins

**mat-table:**
- Директива Angular Material для таблицы
- Заменяет стандартный `<table>` на Material компонент

**[dataSource]="dataSource":**
- Property binding к массиву данных
- `dataSource` - свойство из компонента
- Тип: `Report[]`

**matSort:**
- Директива для активации сортировки
- Связывается с `@ViewChild(MatSort) sort` в компоненте

**mat-elevation-z1:**
- Material Design класс для тени (elevation level 1)
- Уровни: z0 (нет тени) до z24 (максимальная тень)

**full-width:**
- Кастомный CSS класс (width: 100%)

### Колонка: ID

```html
<ng-container matColumnDef="id">
  <th mat-header-cell *matHeaderCellDef mat-sort-header="id">ID</th>
  <td mat-cell *matCellDef="let row">{{ row.id }}</td>
</ng-container>
```

**ng-container:**
- Структурный элемент Angular (не рендерится в DOM)
- Группирует заголовок и ячейку колонки

**matColumnDef="id":**
- Определение колонки с идентификатором "id"
- Должен совпадать с элементом в `displayedColumns`

**Заголовок (th):**
```html
<th mat-header-cell *matHeaderCellDef mat-sort-header="id">ID</th>
```
- `mat-header-cell` - директива для заголовка
- `*matHeaderCellDef` - structural directive (определяет заголовок)
- `mat-sort-header="id"` - делает заголовок кликабельным для сортировки
- Текст: "ID" - отображаемое название

**Ячейка (td):**
```html
<td mat-cell *matCellDef="let row">{{ row.id }}</td>
```
- `mat-cell` - директива для ячейки
- `*matCellDef="let row"` - создаёт локальную переменную `row` для каждой строки
- `{{ row.id }}` - interpolation, выводит значение id
- Пример вывода: "RPT-1730284800000"

### Колонка: Название

```html
<ng-container matColumnDef="name">
  <th mat-header-cell *matHeaderCellDef mat-sort-header="name">Название</th>
  <td mat-cell *matCellDef="let row">{{ row.name }}</td>
</ng-container>
```

**Аналогично колонке ID:**
- Сортируемая колонка
- Отображает `row.name`
- Пример: "Q4 Behavior Analysis"

### Колонка: Тип отчёта

```html
<ng-container matColumnDef="reportType">
  <th mat-header-cell *matHeaderCellDef mat-sort-header="reportType">Тип</th>
  <td mat-cell *matCellDef="let row">{{ row.items.reportType === 'single' ? 'Одиночный' : 'Датасет' }}</td>
</ng-container>
```

**Ternary operator в interpolation:**
```html
{{ row.items.reportType === 'single' ? 'Одиночный' : 'Датасет' }}
```

**Логика:**
- Если `row.items.reportType === 'single'` → "Одиночный"
- Иначе → "Датасет"

**Доступ к вложенным свойствам:**
```typescript
row.items.reportType  // Не row.reportType
```

**Возможные значения:**
- `'single'` → "Одиночный" (один интервью)
- `'dataset'` → "Датасет" (несколько интервью)

**Альтернатива через pipe:**
```typescript
// В компоненте:
reportTypeLabel(type: string): string {
  return type === 'single' ? 'Одиночный' : 'Датасет';
}

// В шаблоне:
{{ reportTypeLabel(row.items.reportType) }}
```

### Колонка: Количество интервью

```html
<ng-container matColumnDef="interviewCount">
  <th mat-header-cell *matHeaderCellDef mat-sort-header="interviewCount">Интервью</th>
  <td mat-cell *matCellDef="let row" class="table-number">{{ row.items.interviewUuids?.length || 0 }}</td>
</ng-container>
```

**Optional chaining и default value:**
```html
{{ row.items.interviewUuids?.length || 0 }}
```

**Логика:**
- `row.items.interviewUuids` - массив UUID интервью
- `?.length` - безопасный доступ к length (если undefined → undefined)
- `|| 0` - если undefined, вернёт 0

**Примеры:**
```typescript
interviewUuids: ['uuid1', 'uuid2', 'uuid3']  → 3
interviewUuids: []                           → 0
interviewUuids: undefined                    → 0
```

**table-number:**
- CSS класс для выравнивания чисел (обычно вправо)
- Моноширинный шрифт для лучшей читаемости

### Колонка: Статус

```html
<ng-container matColumnDef="status">
  <th mat-header-cell *matHeaderCellDef mat-sort-header="status">Статус</th>
  <td mat-cell *matCellDef="let row">
    <span [class]="'status-badge status-' + row.status">
      {{ row.status === 'pending' ? 'Ожидание' :
         row.status === 'processing' ? 'Обработка' :
         row.status === 'ready' ? 'Готов' : 'Ошибка' }}
    </span>
  </td>
</ng-container>
```

**Dynamic class binding:**
```html
[class]="'status-badge status-' + row.status"
```

**Результат:**
- `row.status = 'pending'` → `class="status-badge status-pending"`
- `row.status = 'ready'` → `class="status-badge status-ready"`

**CSS стили (пример):**
```css
.status-badge {
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 12px;
  font-weight: 500;
}

.status-pending { background: #FFF3E0; color: #E65100; }
.status-processing { background: #E3F2FD; color: #1565C0; }
.status-ready { background: #E8F5E9; color: #2E7D32; }
.status-failed { background: #FFEBEE; color: #C62828; }
```

**Nested ternary для текста:**
```html
{{ row.status === 'pending' ? 'Ожидание' :
   row.status === 'processing' ? 'Обработка' :
   row.status === 'ready' ? 'Готов' : 'Ошибка' }}
```

**Маппинг значений:**
- `'pending'` → "Ожидание"
- `'processing'` → "Обработка"
- `'ready'` → "Готов"
- `'failed'` (или любое другое) → "Ошибка"

**Альтернатива через pipe:**
```typescript
// status-label.pipe.ts
@Pipe({ name: 'statusLabel' })
export class StatusLabelPipe implements PipeTransform {
  transform(status: string): string {
    const labels = {
      pending: 'Ожидание',
      processing: 'Обработка',
      ready: 'Готов',
      failed: 'Ошибка'
    };
    return labels[status] || 'Неизвестно';
  }
}

// В шаблоне:
{{ row.status | statusLabel }}
```

### Колонка: Дата создания

```html
<ng-container matColumnDef="createdAt">
  <th mat-header-cell *matHeaderCellDef mat-sort-header="createdAt">Дата создания</th>
  <td mat-cell *matCellDef="let row" class="table-number">{{ row.items.createdAt | date:'yyyy-MM-dd HH:mm' }}</td>
</ng-container>
```

**Angular DatePipe:**
```html
{{ row.items.createdAt | date:'yyyy-MM-dd HH:mm' }}
```

**Формат:**
- `yyyy` - год (4 цифры): 2025
- `MM` - месяц (2 цифры): 01-12
- `dd` - день (2 цифры): 01-31
- `HH` - часы (24-часовой формат): 00-23
- `mm` - минуты: 00-59

**Примеры:**
```typescript
'2025-10-30T15:30:45.123Z' → '2025-10-30 15:30'
'2025-01-15T09:05:00.000Z' → '2025-01-15 09:05'
```

**Другие форматы:**
```html
{{ date | date:'short' }}           // 10/30/25, 3:30 PM
{{ date | date:'medium' }}          // Oct 30, 2025, 3:30:45 PM
{{ date | date:'long' }}            // October 30, 2025 at 3:30:45 PM GMT+7
{{ date | date:'dd.MM.yyyy' }}      // 30.10.2025
{{ date | date:'EEEE, MMMM d' }}    // Wednesday, October 30
```

**Локализация:**
```typescript
// app.config.ts
import { registerLocaleData } from '@angular/common';
import localeRu from '@angular/common/locales/ru';

registerLocaleData(localeRu);

// В шаблоне:
{{ date | date:'medium':'':'ru' }}  // 30 окт. 2025 г., 15:30:45
```

### Колонка: Действия

```html
<ng-container matColumnDef="actions">
  <th mat-header-cell *matHeaderCellDef>Actions</th>
  <td mat-cell *matCellDef="let row" class="table-actions">
    <button mat-icon-button aria-label="View" (click)="$event.stopPropagation(); onView(row)">
      <mat-icon>visibility</mat-icon>
    </button>
    <button mat-icon-button aria-label="Share" (click)="$event.stopPropagation(); onShare(row)">
      <mat-icon>ios_share</mat-icon>
    </button>
    <button mat-icon-button aria-label="Download" (click)="$event.stopPropagation(); onDownload(row)">
      <mat-icon>download</mat-icon>
    </button>
  </td>
</ng-container>
```

**Заголовок без сортировки:**
```html
<th mat-header-cell *matHeaderCellDef>Actions</th>
```
- Нет `mat-sort-header` - колонка не сортируемая
- Логично, т.к. действия не имеют значения для сортировки

**mat-icon-button:**
- Material Design кнопка с иконкой
- Круглая, без фона, ripple эффект

**aria-label:**
```html
aria-label="View"
```
- Accessibility атрибут для screen readers
- Описывает действие кнопки

**Event binding с stopPropagation:**
```html
(click)="$event.stopPropagation(); onView(row)"
```

**Почему stopPropagation?**
- Строка таблицы тоже кликабельна: `(click)="openDetails(row)"`
- Без `stopPropagation()` клик на кнопку вызовет оба обработчика:
  1. `onView(row)` - обработчик кнопки
  2. `openDetails(row)` - обработчик строки (через bubbling)
- `stopPropagation()` останавливает всплытие события

**$event:**
- Специальная переменная Angular, содержит объект события
- Тип: `MouseEvent`
- Методы: `.stopPropagation()`, `.preventDefault()`

**Порядок выполнения:**
```typescript
(click)="$event.stopPropagation(); onView(row)"
//        ↑                        ↑
//        1. Останавливаем событие   2. Вызываем метод
```

**mat-icon:**
```html
<mat-icon>visibility</mat-icon>
<mat-icon>ios_share</mat-icon>
<mat-icon>download</mat-icon>
```
- Material Icons из Google Fonts
- Названия иконок: https://fonts.google.com/icons

**Альтернативные иконки:**
```html
<mat-icon>edit</mat-icon>          <!-- Редактировать -->
<mat-icon>delete</mat-icon>        <!-- Удалить -->
<mat-icon>more_vert</mat-icon>     <!-- Меню -->
<mat-icon fontSet="fa" fontIcon="fa-heart"></mat-icon>  <!-- Font Awesome -->
```

### Определение строк таблицы

```html
<tr mat-header-row *matHeaderRowDef="displayedColumns"></tr>
<tr mat-row *matRowDef="let row; columns: displayedColumns;" class="clickable" (click)="openDetails(row)"></tr>
```

**Header row:**
```html
<tr mat-header-row *matHeaderRowDef="displayedColumns"></tr>
```
- `mat-header-row` - директива для строки заголовков
- `*matHeaderRowDef` - structural directive, определяет какие колонки показывать
- `displayedColumns` - массив из компонента:
  ```typescript
  displayedColumns = ['id', 'name', 'reportType', 'interviewCount', 'status', 'createdAt', 'actions'];
  ```

**Data row:**
```html
<tr mat-row *matRowDef="let row; columns: displayedColumns;" class="clickable" (click)="openDetails(row)"></tr>
```

**Разбор:**
- `mat-row` - директива для строки данных
- `*matRowDef="let row; columns: displayedColumns;"`:
  - `let row` - создаёт переменную row для каждой строки
  - `columns: displayedColumns` - определяет какие колонки показывать
- `class="clickable"` - CSS класс для визуального feedback (cursor: pointer, hover)
- `(click)="openDetails(row)"` - обработчик клика на всю строку

**CSS для clickable:**
```css
.clickable {
  cursor: pointer;
  transition: background-color 0.2s;
}

.clickable:hover {
  background-color: rgba(0, 0, 0, 0.04);
}
```

## Структура Material Table

### Анатомия mat-table:

```
<table mat-table [dataSource]="data">

  <!-- Определения колонок -->
  <ng-container matColumnDef="col1">
    <th mat-header-cell *matHeaderCellDef>Header 1</th>
    <td mat-cell *matCellDef="let row">{{ row.col1 }}</td>
  </ng-container>

  <ng-container matColumnDef="col2">
    <th mat-header-cell *matHeaderCellDef>Header 2</th>
    <td mat-cell *matCellDef="let row">{{ row.col2 }}</td>
  </ng-container>

  <!-- Определения строк -->
  <tr mat-header-row *matHeaderRowDef="['col1', 'col2']"></tr>
  <tr mat-row *matRowDef="let row; columns: ['col1', 'col2']"></tr>

</table>
```

### Порядок рендеринга:

1. Angular обрабатывает `<ng-container matColumnDef>`
2. Создаёт внутренние структуры для колонок
3. Рендерит `<tr mat-header-row>` используя определения заголовков
4. Для каждой строки данных рендерит `<tr mat-row>` используя определения ячеек

## Angular Template синтаксис

### Property Binding

```html
[property]="expression"
[dataSource]="dataSource"
[class]="dynamicClass"
```

### Event Binding

```html
(event)="handler($event)"
(click)="onClick()"
(click)="$event.stopPropagation(); onClick()"
```

### Two-way Binding

```html
[(ngModel)]="property"
```

### Interpolation

```html
{{ expression }}
{{ row.id }}
{{ row.status === 'ready' ? 'Готов' : 'Не готов' }}
```

### Structural Directives

```html
*ngIf="condition"
*ngFor="let item of items"
*ngSwitch="value"
*matHeaderCellDef
*matCellDef="let row"
```

### Pipes

```html
{{ value | pipe }}
{{ date | date:'yyyy-MM-dd' }}
{{ text | uppercase }}
{{ number | number:'1.2-2' }}
```

## Accessibility (a11y)

### ARIA атрибуты

```html
aria-label="View"
aria-label="Share"
aria-label="Download"
```

### Semantic HTML

```html
<table> для табличных данных
<th> для заголовков
<td> для ячеек
<button> для действий
```

### Keyboard navigation

Material Table автоматически поддерживает:
- Tab для навигации между кнопками
- Enter/Space для активации кнопок
- Arrow keys для навигации (с mat-selection)

## Responsive design

### Overflow handling

```css
.table-wrap {
  overflow-x: auto;
}
```

### Mobile optimization

```css
@media (max-width: 768px) {
  .table-number {
    display: none; /* Скрыть менее важные колонки */
  }

  .page-actions {
    margin-bottom: 16px;
  }
}
```

## Интеграция с компонентом

### Data flow

```
Component:
  dataSource: Report[] = [...]
       ↓
Template:
  [dataSource]="dataSource"
       ↓
Material Table:
  Рендерит строки для каждого Report
       ↓
User interaction:
  Click on row → openDetails(row)
  Click on button → onView(row) / onShare(row) / onDownload(row)
```

### Event flow

```
User clicks "View" button
       ↓
(click)="$event.stopPropagation(); onView(row)"
       ↓
1. $event.stopPropagation() prevents row click
2. Component.onView(row) called
       ↓
onView logs and calls openDetails
       ↓
Router navigates to /report/:uuid
```

## Лучшие практики

### 1. Используйте track by для *ngFor (если применимо)

```html
<tr *ngFor="let row of rows; trackBy: trackByUuid"></tr>

// В компоненте:
trackByUuid(index: number, item: Report): string {
  return item.uuid;
}
```

### 2. Избегайте сложной логики в шаблонах

```html
<!-- ПЛОХО: -->
{{ row.items.interviewUuids?.filter(uuid => isActive(uuid)).length || 0 }}

<!-- ХОРОШО: -->
{{ getActiveInterviewCount(row) }}
```

### 3. Используйте pipes для трансформации

```html
{{ row.items.createdAt | date:'yyyy-MM-dd HH:mm' }}
{{ row.status | statusLabel }}
```

### 4. StopPropagation для вложенных кликов

```html
<tr (click)="onRowClick()">
  <td>
    <button (click)="$event.stopPropagation(); onButtonClick()">
      Click me
    </button>
  </td>
</tr>
```

## Заключение

Шаблон `list.component.html` - это хорошо структурированный Material Table с:

- **7 колонками** (ID, название, тип, количество, статус, дата, действия)
- **Сортировкой** по всем колонкам кроме actions
- **Навигацией** через клик на строку
- **Quick actions** для каждой строки
- **Правильной обработкой** событий (stopPropagation)
- **Accessibility** поддержкой (aria-labels)
- **Material Design** компонентами

Шаблон следует best practices Angular и Material Design, обеспечивая отличный UX и поддерживаемый код.
