# Документация: list.component.ts

## Расположение файла

```
src/app/pages/report/list/list.component.ts
```

## Назначение

`ListComponent` - компонент для отображения списка отчётов в виде сортируемой таблицы. Предоставляет функции просмотра, навигации и быстрых действий над отчётами (view, share, download).

## Размер и структура

- **Размер:** 95 строк
- **Тип:** Angular Standalone Component
- **Основные функции:**
  - Отображение списка отчётов в Material Table
  - Сортировка по колонкам
  - Навигация к детальному просмотру
  - Quick actions (просмотр, шаринг, скачивание)

## Зависимости

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { CommonModule } from '@angular/common';
import { MatTableModule } from '@angular/material/table';
import { MatButtonModule } from '@angular/material/button';
import { MatIconModule } from '@angular/material/icon';
import { Router, RouterModule } from '@angular/router';
import { MatSort, MatSortModule } from '@angular/material/sort';
import { ReportDataService } from '../data.service';
import { Report } from '../../../models/report.model';
```

**Объяснение модулей:**

- **Angular Core:**
  - `Component` - декоратор для определения компонента
  - `OnInit` - interface для lifecycle hook
  - `ViewChild` - декоратор для получения ссылки на дочерний элемент (MatSort)

- **CommonModule:**
  - Предоставляет базовые директивы: `*ngIf`, `*ngFor`, `*ngSwitch`, pipes

- **Material Modules:**
  - `MatTableModule` - компонент таблицы
  - `MatButtonModule` - кнопки
  - `MatIconModule` - иконки
  - `MatSortModule` - функциональность сортировки

- **Router:**
  - `Router` - навигация программно
  - `RouterModule` - директива `[routerLink]`

- **Services & Models:**
  - `ReportDataService` - доступ к данным отчётов
  - `Report` - TypeScript interface модели отчёта

## Полный код с объяснениями

### Component декоратор

```typescript
@Component({
  selector: 'app-report-list',
  standalone: true,
  imports: [CommonModule, MatTableModule, MatButtonModule, MatIconModule, MatSortModule, RouterModule],
  templateUrl: './list.component.html',
  styleUrls: ['./list.component.css']
})
```

**Объяснение свойств:**

**selector: 'app-report-list':**
- CSS селектор для использования компонента
- Использование: `<app-report-list></app-report-list>`

**standalone: true:**
- Angular 14+ standalone компонент
- Не требует NgModule
- Импорты указываются прямо в компоненте

**imports:**
- Список модулей, необходимых компоненту
- В standalone компонентах импорты обязательны

**templateUrl & styleUrls:**
- Путь к HTML шаблону
- Путь к CSS стилям

### Класс компонента

```typescript
export class ListComponent implements OnInit {
  displayedColumns: string[] = ['id', 'name', 'reportType', 'interviewCount', 'status', 'createdAt', 'actions'];
  @ViewChild(MatSort, { static: true }) sort!: MatSort;
  private originalData: Report[] = [];
  dataSource: Report[] = [];

  constructor(
    private readonly dataService: ReportDataService,
    private readonly router: Router
  ) {}
```

**Свойства:**

**displayedColumns:**
```typescript
displayedColumns: string[] = ['id', 'name', 'reportType', 'interviewCount', 'status', 'createdAt', 'actions'];
```
- Определяет какие колонки показывать в таблице
- Порядок в массиве = порядок в таблице
- Используется в `*matHeaderRowDef` и `*matRowDef`

**sort (ViewChild):**
```typescript
@ViewChild(MatSort, { static: true }) sort!: MatSort;
```
- `@ViewChild` - получает ссылку на `MatSort` директиву из шаблона
- `static: true` - доступно в `ngOnInit` (до рендера)
- `!` - non-null assertion (TypeScript знает что это не undefined)

**originalData:**
```typescript
private originalData: Report[] = [];
```
- Хранит исходные данные без сортировки
- `private` - не доступно в шаблоне
- Нужно для пересортировки при изменении направления

**dataSource:**
```typescript
dataSource: Report[] = [];
```
- Данные для отображения в таблице
- `public` (по умолчанию) - доступно в шаблоне
- Обновляется при сортировке

**constructor:**
```typescript
constructor(
  private readonly dataService: ReportDataService,
  private readonly router: Router
) {}
```
- Dependency Injection
- `readonly` - нельзя переприсвоить (не путать с immutability)

### ngOnInit - Инициализация компонента

```typescript
ngOnInit(): void {
  if (this.sort) {
    this.sort.sortChange.subscribe(() => this.applySort());
  }

  this.dataService.getAll().subscribe(reports => {
    this.originalData = reports;
    this.applySort();
  });
}
```

**Логика инициализации:**

**1. Подписка на изменение сортировки:**
```typescript
if (this.sort) {
  this.sort.sortChange.subscribe(() => this.applySort());
}
```
- `this.sort` может быть undefined (проверка безопасности)
- `sortChange` - Observable, эмитит когда пользователь кликает на заголовок
- `applySort()` - вызывается при каждом изменении сортировки

**2. Загрузка данных:**
```typescript
this.dataService.getAll().subscribe(reports => {
  this.originalData = reports;
  this.applySort();
});
```
- `getAll()` возвращает `Observable<Report[]>`
- Сохраняем в `originalData` для возможности пересортировки
- Вызываем `applySort()` для применения текущей сортировки

**Почему подписка не отписывается?**
- В Demo режиме `getAll()` возвращает BehaviorSubject
- Подписка живёт всё время жизни компонента
- При изменении данных (create/update/delete) таблица автоматически обновится

**Best practice для отписки:**
```typescript
// Для production кода:
private destroy$ = new Subject<void>();

ngOnInit() {
  this.dataService.getAll()
    .pipe(takeUntil(this.destroy$))
    .subscribe(...);
}

ngOnDestroy() {
  this.destroy$.next();
  this.destroy$.complete();
}
```

### openDetails - Навигация к детальному просмотру

```typescript
openDetails(row: Report): void {
  this.router.navigate(['/report', row.uuid]);
}
```

**Логика:**
- Навигирует к `/report/:uuid`
- Использует UUID для маршрутизации (не id)
- Вызывается при клике на строку таблицы

**Router.navigate:**
```typescript
this.router.navigate(['/report', row.uuid]);
// Результат: /report/rpt-xxxx-xxxx-xxxx
```

**Альтернативный синтаксис:**
```typescript
this.router.navigate(['/report', row.uuid], {
  queryParams: { source: 'list' }
});
// Результат: /report/rpt-xxxx?source=list
```

### onView - Обработчик кнопки "View"

```typescript
onView(row: Report): void {
  console.log('[ReportList] View clicked:', row.uuid);
  this.openDetails(row);
}
```

**Логика:**
- Вызывается при клике на иконку "visibility"
- Логирует действие
- Делегирует навигацию в `openDetails()`

**Зачем отдельный метод?**
- Можно добавить дополнительную логику (аналитику, проверки)
- Явное разделение событий (клик на строку vs клик на кнопку)

### onShare - Обработчик кнопки "Share"

```typescript
onShare(row: Report): void {
  console.log('[ReportList] Share clicked:', row.uuid);
}
```

**Текущая реализация:**
- Только логирование (placeholder)

**Будущая реализация:**
```typescript
onShare(row: Report): void {
  const shareUrl = `${window.location.origin}/report/${row.uuid}`;

  if (navigator.share) {
    navigator.share({
      title: row.name,
      text: `Check out this report: ${row.name}`,
      url: shareUrl
    });
  } else {
    navigator.clipboard.writeText(shareUrl);
    this.snackBar.open('Link copied to clipboard', 'Close', {
      duration: 3000
    });
  }
}
```

### onDownload - Обработчик кнопки "Download"

```typescript
onDownload(row: Report): void {
  console.log('[ReportList] Download PDF clicked:', row.uuid);
}
```

**Текущая реализация:**
- Только логирование (placeholder)

**Будущая реализация:**
```typescript
onDownload(row: Report): void {
  this.reportPdfService.generatePdf(row).subscribe(blob => {
    const url = window.URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = url;
    link.download = `${row.id}_${row.name}.pdf`;
    link.click();
    window.URL.revokeObjectURL(url);
  });
}
```

### applySort - Применение сортировки

```typescript
private applySort(): void {
  if (!this.sort || !this.sort.active || this.sort.direction === '') {
    this.dataSource = [...this.originalData];
    return;
  }
  const active = this.sort.active;
  const direction = this.sort.direction === 'asc' ? 1 : -1;
  this.dataSource = [...this.originalData].sort((a, b) => {
    let valA: any;
    let valB: any;
    if (active === 'reportType') {
      valA = a.items.reportType;
      valB = b.items.reportType;
    } else if (active === 'interviewCount') {
      valA = a.items.interviewUuids?.length || 0;
      valB = b.items.interviewUuids?.length || 0;
    } else if (active === 'createdAt') {
      valA = a.items.createdAt;
      valB = b.items.createdAt;
    } else {
      valA = (a as any)[active];
      valB = (b as any)[active];
    }
    return this.compare(valA, valB) * direction;
  });
}
```

**Пошаговая логика:**

**1. Проверка условий для сортировки:**
```typescript
if (!this.sort || !this.sort.active || this.sort.direction === '') {
  this.dataSource = [...this.originalData];
  return;
}
```
- `!this.sort` - MatSort не инициализирован
- `!this.sort.active` - нет активной колонки сортировки
- `this.sort.direction === ''` - сортировка отключена

При любом из условий - показываем исходные данные

**2. Определение направления:**
```typescript
const active = this.sort.active;  // Название колонки ('id', 'name', etc.)
const direction = this.sort.direction === 'asc' ? 1 : -1;
```
- `direction: 1` - ascending (возрастание)
- `direction: -1` - descending (убывание)

**3. Извлечение значений для сравнения:**
```typescript
if (active === 'reportType') {
  valA = a.items.reportType;
  valB = b.items.reportType;
} else if (active === 'interviewCount') {
  valA = a.items.interviewUuids?.length || 0;
  valB = b.items.interviewUuids?.length || 0;
} else if (active === 'createdAt') {
  valA = a.items.createdAt;
  valB = b.items.createdAt;
} else {
  valA = (a as any)[active];
  valB = (b as any)[active];
}
```

**Почему разные ветки?**

- **reportType, interviewCount, createdAt** - вложенные в `items`:
  ```typescript
  report.items.reportType       // Не report.reportType
  report.items.interviewUuids   // Не report.interviewUuids
  ```

- **id, name, status** - на верхнем уровне:
  ```typescript
  report.id
  report.name
  report.status
  ```

**Optional chaining:**
```typescript
a.items.interviewUuids?.length || 0
```
- `?.` - безопасный доступ (если undefined - вернёт undefined)
- `|| 0` - значение по умолчанию если undefined

**Type assertion:**
```typescript
valA = (a as any)[active];
```
- `as any` - отключаем type checking для динамического доступа
- Альтернатива: `valA = a[active as keyof Report]`

**4. Сортировка:**
```typescript
this.dataSource = [...this.originalData].sort((a, b) => {
  return this.compare(valA, valB) * direction;
});
```
- `[...this.originalData]` - создаём новый массив (immutability)
- `.sort()` - встроенная функция сортировки
- `this.compare()` - кастомная функция сравнения
- `* direction` - меняет порядок для descending

### compare - Универсальная функция сравнения

```typescript
private compare(a: any, b: any): number {
  if (a == null && b == null) return 0;
  if (a == null) return -1;
  if (b == null) return 1;
  if (typeof a === 'number' && typeof b === 'number') return a - b;
  const da = new Date(a as any).getTime();
  const db = new Date(b as any).getTime();
  if (!isNaN(da) && !isNaN(db)) return da - db;
  return String(a).localeCompare(String(b));
}
```

**Логика сравнения (по приоритету):**

**1. Обработка null/undefined:**
```typescript
if (a == null && b == null) return 0;  // Оба null - равны
if (a == null) return -1;              // a null - a меньше
if (b == null) return 1;               // b null - b меньше
```
- `== null` проверяет и null, и undefined
- null всегда "меньше" любого значения

**2. Числа:**
```typescript
if (typeof a === 'number' && typeof b === 'number') return a - b;
```
- Простое арифметическое сравнение
- Результат: отрицательное (a < b), 0 (равны), положительное (a > b)

**3. Даты:**
```typescript
const da = new Date(a as any).getTime();
const db = new Date(b as any).getTime();
if (!isNaN(da) && !isNaN(db)) return da - db;
```
- Пробуем распарсить как даты
- `.getTime()` - миллисекунды с эпохи Unix
- Если обе валидные даты - сравниваем как числа

**4. Строки (fallback):**
```typescript
return String(a).localeCompare(String(b));
```
- Конвертируем в строку
- `localeCompare()` - учитывает locale (правильная сортировка для разных языков)
- Поддерживает кириллицу, Unicode и т.д.

**Примеры:**

```typescript
compare(5, 10)           // -5 (5 < 10)
compare("abc", "xyz")    // -1 (abc < xyz)
compare("2025-10-30", "2025-11-01")  // отрицательное (30 октября < 1 ноября)
compare(null, 5)         // -1 (null < 5)
compare("Москва", "Санкт-Петербург")  // отрицательное (М < С в кириллице)
```

## Потоки данных

### Lifecycle компонента:

```
1. Constructor
   ↓
2. ngOnInit
   ↓
   ├─> Subscribe to sort.sortChange
   │   ↓
   │   └─> applySort() при каждом изменении
   │
   └─> dataService.getAll()
       ↓
       └─> originalData = reports
           ↓
           └─> applySort()
               ↓
               └─> dataSource = sorted data
                   ↓
                   └─> Template рендерит таблицу
```

### Сортировка:

```
User clicks column header
   ↓
MatSort.sortChange emits
   ↓
applySort() called
   ↓
Extract values for active column
   ↓
compare() each pair
   ↓
Apply direction (* 1 or * -1)
   ↓
dataSource updated
   ↓
Angular change detection
   ↓
Table re-renders
```

### Навигация:

```
User clicks row / View button
   ↓
openDetails(row) / onView(row)
   ↓
router.navigate(['/report', uuid])
   ↓
Angular Router
   ↓
DetailComponent loads
```

## Лучшие практики и паттерны

### 1. Immutability при сортировке

```typescript
// GOOD: Создаём новый массив
this.dataSource = [...this.originalData].sort(...);

// BAD: Мутируем исходный массив
this.originalData.sort(...); // ❌
this.dataSource = this.originalData;
```

### 2. ViewChild с static flag

```typescript
@ViewChild(MatSort, { static: true }) sort!: MatSort;
```
- `static: true` - доступно в ngOnInit
- Использовать если элемент всегда в DOM (не в *ngIf)

### 3. Универсальная функция compare

```typescript
private compare(a: any, b: any): number
```
- Обрабатывает null/undefined
- Поддерживает числа, даты, строки
- Использует localeCompare для строк

### 4. Разделение concerns

```typescript
openDetails(row)  // Навигация
onView(row)       // Логирование + навигация
onShare(row)      // Будущая функция sharing
```

## Связь с другими компонентами

```
ListComponent
   ↓
   ├─> ReportDataService (данные)
   │   ↓
   │   └─> Observable<Report[]>
   │
   ├─> Router (навигация)
   │   ↓
   │   └─> DetailComponent
   │
   └─> Template (list.component.html)
       ↓
       └─> MatTable + MatSort
```

## Возможные улучшения

### 1. Pagination

```typescript
@ViewChild(MatPaginator) paginator!: MatPaginator;

ngAfterViewInit() {
  this.dataSource.paginator = this.paginator;
}
```

### 2. Filtering

```typescript
applyFilter(filterValue: string) {
  this.dataSource.filter = filterValue.trim().toLowerCase();
}
```

### 3. Selection

```typescript
selection = new SelectionModel<Report>(true, []);

isAllSelected() {
  return this.selection.selected.length === this.dataSource.length;
}

masterToggle() {
  this.isAllSelected()
    ? this.selection.clear()
    : this.dataSource.forEach(row => this.selection.select(row));
}
```

### 4. Real-time updates

```typescript
ngOnInit() {
  this.dataService.getAll()
    .pipe(takeUntil(this.destroy$))
    .subscribe(reports => {
      this.originalData = reports;
      this.applySort();
    });
}
```

## Заключение

`ListComponent` - это хорошо структурированный компонент списка с поддержкой:
- Material Design таблицы
- Кастомной сортировки по любым полям
- Навигации к деталям
- Quick actions
- Реактивного обновления данных

Компонент следует best practices Angular и Material Design, обеспечивая хороший UX и поддерживаемый код.
