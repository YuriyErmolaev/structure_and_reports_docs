# Детальная документация по всем файлам раздела Report

## Обзор

Полное описание каждого файла из `/src/app/pages/report/` с его содержимым, назначением и ключевыми моментами.

---

## Сервисы (корень report/)

### data.service.ts

**Расположение:** `/src/app/pages/report/data.service.ts`

**Размер:** ~110 строк

**Назначение:** Фасад для доступа к данным отчетов, выбирает между API и Demo режимом

**Импорты:**
```typescript
import { Injectable } from '@angular/core';
import { Observable, of } from 'rxjs';
import { catchError, switchMap } from 'rxjs/operators';
import { Report } from '../../models/report.model';
import { DataSourceService } from '../../services/data-source.service';
import { ReportDemoService } from './demo.service';
import { ReportApiService } from './api.service';
```

**Декоратор:**
```typescript
@Injectable({ providedIn: 'root' })
```
- Singleton на уровне приложения
- Автоматически доступен для injection везде

**Constructor:**
```typescript
constructor(
  private dataSource: DataSourceService,
  private demoService: ReportDemoService,
  private apiService: ReportApiService
) {}
```

**Ключевые методы:**

1. **getAll(): Observable<Report[]>**
   - Возвращает все отчеты
   - API режим с fallback на Demo

2. **getById(id: string): Observable<Report | undefined>**
   - Поиск по human-readable ID

3. **getByUuid(uuid: string): Observable<Report | undefined>**
   - Поиск по UUID

4. **create(report: Partial<Report>): Observable<Report>**
   - Создание нового отчета

5. **update(updated: Report): Observable<void>**
   - Обновление существующего отчета

6. **delete(uuid: string): Observable<void>**
   - Удаление отчета

7. **generateAnalysisForReport(interviewUuids: string[], patterns?: any): Observable<any>**
   - Генерация анализа для отчета

**Паттерн Fallback:**

Каждый метод использует:
```typescript
if (this.dataSource.shouldUseApi()) {
  return this.apiService.method().pipe(
    catchError(err => {
      console.warn('[ReportDataService] API failed, fallback to demo:', err);
      return this.demoService.method();
    })
  );
}
return this.demoService.method();
```

**Особенности:**
- Прозрачное переключение между источниками данных
- Автоматический fallback при ошибках
- Единообразный Observable интерфейс
- Логирование для отладки

---

### api.service.ts

**Расположение:** `/src/app/pages/report/api.service.ts`

**Размер:** ~87 строк

**Назначение:** HTTP клиент для работы с backend API отчетов

**Импорты:**
```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable, of } from 'rxjs';
import { map, catchError } from 'rxjs/operators';
import { Report } from '../../models/report.model';
import { DataSourceService } from '../../services/data-source.service';
```

**Constructor:**
```typescript
constructor(
  private http: HttpClient,
  private dataSource: DataSourceService
) {}
```

**Вспомогательный метод:**
```typescript
private getApiUrl(path: string): string {
  return `${this.dataSource.getApiRoot()}${path}`;
}
```
- Формирует полный URL из базового пути и endpoint

**REST endpoints:**

1. **GET /reports** - getAll()
2. **GET /reports/by-id/{id}** - getById()
3. **GET /reports/{uuid}** - getByUuid()
4. **POST /reports** - create()
5. **PUT /reports/{uuid}** - update()
6. **DELETE /reports/{uuid}** - delete()
7. **POST /reports/analyze** - generateAnalysisForReport()

**Generic типы:**
```typescript
this.http.get<Report[]>(url)
this.http.post<Report>(url, body)
```
- Type safety для HTTP запросов
- TypeScript проверяет типы ответов

**Обработка ошибок:**
```typescript
catchError(err => {
  console.error('[ReportApiService] method failed:', err);
  throw err; // или return of(undefined)
})
```

**Особенности:**
- RESTful API design
- Generic типы для type safety
- Логирование ошибок
- map/catchError для трансформации ответов

---

### demo.service.ts

**Расположение:** `/src/app/pages/report/demo.service.ts`

**Размер:** ~140 строк

**Назначение:** Локальные demo данные с localStorage персистентностью

**Импорты:**
```typescript
import { Injectable } from '@angular/core';
import { BehaviorSubject, Observable, of } from 'rxjs';
import { Report, ReportList } from '../../models/report.model';
import demo from './json-datas/demo.json';
```

**Константы:**
```typescript
private readonly storageKey = 'laboratory-demo-overrides-v1';
private readonly base: Report[] = (demo as ReportList).units ?? [];
private readonly subject = new BehaviorSubject<Report[]>(this.mergeOverrides(this.base));
```

**Логика инициализации:**
```
demo.json (статические данные)
    ↓
loadOverrides() из localStorage
    ↓
mergeOverrides() объединяет base + overrides
    ↓
BehaviorSubject инициализируется
```

**Ключевые методы:**

1. **getAll(): Observable<Report[]>**
   ```typescript
   return this.subject.asObservable();
   ```
   - Возвращает Observable от BehaviorSubject
   - Автоматически эмитит обновления

2. **getByUuid(uuid: string): Observable<Report | undefined>**
   ```typescript
   return new Observable(subscriber => {
     const sub = this.subject.subscribe(list => {
       subscriber.next(list.find(s => s.uuid === uuid));
     });
     return () => sub.unsubscribe();
   });
   ```
   - Создает производный Observable
   - Автоматически находит элемент по uuid

3. **create(report: Partial<Report>): Report**
   - Добавляет новый отчет в список
   - Генерирует UUID если не указан
   - Сохраняет в localStorage

4. **update(updated: Report): void**
   - Обновляет существующий или добавляет новый
   - Публикует через subject.next()
   - Сохраняет в localStorage

5. **delete(uuid: string): void**
   - Удаляет по uuid через filter()

6. **generateAnalysisForReport(...): Observable<any>**
   - Возвращает mock данные с случайными значениями

**localStorage методы:**

```typescript
private saveOverrides(list: Report[]) {
  const map: Record<string, Report> = {};
  for (const s of list) map[s.uuid] = s;
  localStorage.setItem(this.storageKey, JSON.stringify(map));
}

private loadOverrides(): Record<string, Report> {
  try {
    const raw = localStorage.getItem(this.storageKey);
    if (!raw) return {};
    return JSON.parse(raw) as Record<string, Report>;
  } catch {
    return {};
  }
}
```

**mergeOverrides логика:**
```typescript
private mergeOverrides(base: Report[]): Report[] {
  const overrides: Record<string, Report> = this.loadOverrides();
  return base.map(src => ({ ...src, ...(overrides[src.uuid] ?? {}) }));
}
```

**Особенности:**
- BehaviorSubject для реактивности
- localStorage для персистентности
- Immutable операции (spread operators)
- Mock генерация данных для анализа

---

## JSON Schemas (json-schemas/)

### add-report.schema.ts

**Расположение:** `/src/app/pages/report/json-schemas/add-report.schema.ts`

**Размер:** ~34 строки

**Назначение:** Схема для формы создания отчета

**Содержимое:**
```typescript
import reportSchemaJson from '../../../schemas/report-schema.json';
import { resolveRef } from '../../../services/schema-resolver';

const reportDef = reportSchemaJson.definitions.Report.allOf[1]!.properties!;
const ref = reportSchemaJson.definitions.Report.allOf[0]!.$ref!;
const baseProps = resolveRef(ref + '/properties')!;

export const addReportSchema = {
  title: "Create Report",
  type: "object",
  properties: {
    name: {
      ...baseProps['name'],
      title: "Report Name",
      minLength: 3
    },
    description: {
      ...baseProps['description'],
      title: "Description"
    },
    subtype: {
      ...reportDef['subtype'],
      type: "select",
      title: "Report Type",
      default: "single"
    },
    type: {
      ...reportDef['type'],
      default: "report",
      readOnly: true
    },
    status: {
      ...reportDef['status'],
      default: "pending",
      readOnly: true
    },
    enabled: {
      ...reportDef['enabled'],
      title: "Enabled",
      default: true
    }
  },
  required: ["name", "subtype"]
};
```

**Ключевые моменты:**

1. **Извлечение из JSON Schema:**
   - `allOf[0]` - ссылка на базовый Item
   - `allOf[1]` - специфичные поля Report
   - `resolveRef()` разрешает $ref ссылки

2. **Spread operator:**
   ```typescript
   ...baseProps['name']
   ```
   - Копирует все свойства из JSON Schema
   - Добавляет UI-специфичные поля

3. **UI расширения:**
   - `title` - отображаемое имя
   - `minLength` - валидация
   - `default` - значение по умолчанию
   - `readOnly` - только для чтения

4. **type: "select"** - указывает UI компоненту использовать dropdown

---

### update-report.schema.ts

**Расположение:** `/src/app/pages/report/json-schemas/update-report.schema.ts`

**Размер:** ~32 строки

**Назначение:** Схема для формы редактирования отчета

**Отличия от add-report.schema.ts:**
- Не требует обязательные поля (нет `required`)
- Может обновлять отдельные поля
- Те же свойства, но все опциональные

**Содержимое:**
```typescript
export const updateReportSchema = {
  title: "Update Report",
  type: "object",
  properties: {
    // Те же поля что в add-report, но без required
    name: { ...baseProps['name'], title: "Report Name" },
    description: { ...baseProps['description'], title: "Description" },
    subtype: { ...reportDef['subtype'], type: "select", title: "Report Type" },
    status: { ...reportDef['status'], type: "select", title: "Status" },
    enabled: { ...reportDef['enabled'], title: "Enabled" }
  }
};
```

---

### delete-report.schema.ts

**Расположение:** `/src/app/pages/report/json-schemas/delete-report.schema.ts`

**Размер:** ~22 строки

**Назначение:** Схема для подтверждения удаления отчета

**Содержимое:**
```typescript
import reportSchemaJson from '../../../schemas/report-schema.json';
import { resolveRef } from '../../../services/schema-resolver';

const ref = reportSchemaJson.definitions.Report.allOf[0]!.$ref!;
const baseProps = resolveRef(ref + '/properties')!;

export const deleteReportSchema = {
  title: "Delete Report",
  type: "object",
  properties: {
    name: {
      ...baseProps['name'],
      title: "Report Name"
    },
    id: {
      ...baseProps['id'],
      title: "Report ID"
    }
  },
  required: ["name"]
};
```

**Особенности:**
- Минимальный набор полей для подтверждения
- Только name и id для отображения
- Используется в диалоге удаления

---

## List Component (list/)

### list.component.ts

**Расположение:** `/src/app/pages/report/list/list.component.ts`

**Размер:** ~95 строк

**Назначение:** Компонент списка отчетов с сортировкой

**Декоратор:**
```typescript
@Component({
  selector: 'app-report-list',
  standalone: true,
  imports: [CommonModule, MatTableModule, MatButtonModule, MatIconModule, MatSortModule, RouterModule],
  templateUrl: './list.component.html',
  styleUrls: ['./list.component.css']
})
```

**Свойства:**
```typescript
displayedColumns: string[] = ['id', 'name', 'reportType', 'interviewCount', 'status', 'createdAt', 'actions'];
@ViewChild(MatSort, { static: true }) sort!: MatSort;
private originalData: Report[] = [];
dataSource: Report[] = [];
```

**ngOnInit:**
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

**applySort() - ключевой метод:**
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

**compare() - универсальное сравнение:**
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

**Навигация:**
```typescript
openDetails(row: Report): void {
  this.router.navigate(['/report', row.uuid]);
}
```

---

### list.component.html

**Расположение:** `/src/app/pages/report/list/list.component.html`

**Размер:** ~63 строки

**Назначение:** Шаблон таблицы отчетов

**Структура:**
```html
<div class="page-actions">
  <button class="btn btn-primary" [routerLink]="['/report/create']">Создать</button>
</div>

<div class="table-wrap">
  <table mat-table [dataSource]="dataSource" matSort>
    <!-- Колонки -->
  </table>
</div>
```

**Определение колонок:**
```html
<ng-container matColumnDef="name">
  <th mat-header-cell *matHeaderCellDef mat-sort-header="name">Название</th>
  <td mat-cell *matCellDef="let row">{{ row.name }}</td>
</ng-container>
```

**Вложенные поля:**
```html
<ng-container matColumnDef="reportType">
  <th mat-header-cell *matHeaderCellDef mat-sort-header="reportType">Тип</th>
  <td mat-cell *matCellDef="let row">
    {{ row.items.reportType === 'single' ? 'Одиночный' : 'Датасет' }}
  </td>
</ng-container>
```

**Actions с stopPropagation:**
```html
<ng-container matColumnDef="actions">
  <td mat-cell *matCellDef="let row" class="table-actions">
    <button mat-icon-button (click)="$event.stopPropagation(); onView(row)">
      <mat-icon>visibility</mat-icon>
    </button>
    <button mat-icon-button (click)="$event.stopPropagation(); onShare(row)">
      <mat-icon>ios_share</mat-icon>
    </button>
    <button mat-icon-button (click)="$event.stopPropagation(); onDownload(row)">
      <mat-icon>download</mat-icon>
    </button>
  </td>
</ng-container>
```

**Clickable rows:**
```html
<tr mat-row *matRowDef="let row; columns: displayedColumns;"
    class="clickable" (click)="openDetails(row)"></tr>
```

---

### list.component.css

**Расположение:** `/src/app/pages/report/list/list.component.css`

**Размер:** 2 строки (пустой файл)

**Назначение:** Стили для компонента списка

**Содержимое:**
```css
/* Пустой файл - используются глобальные стили */
```

**Примечание:** Все стили определены в глобальных CSS файлах или через Material Design классы.

---

## Detail Component (detail/)

### detail.component.ts

**Расположение:** `/src/app/pages/report/detail/detail.component.ts`

**Размер:** ~240 строк

**Назначение:** Компонент детального просмотра отчета

**Интерфейсы для UI:**
```typescript
interface BehaviorRow {
  name: string;
  count: number;
  totalDuration: number;
  averageDuration: number;
}

interface ComparisonRow {
  metric: string;
  value: number;
}

interface TransitionRow {
  from: number;
  to: number;
  fromEmotion: string;
  toEmotion: string;
}
```

**Свойства:**
```typescript
uuid = '';
item: Report | null = null;
loading = true;
notFound = false;

behaviorColumns: string[] = ['name', 'count', 'totalDuration', 'averageDuration'];
aiResultsData: BehaviorRow[] = [];
humanResultsData: BehaviorRow[] = [];

comparisonColumns: string[] = ['metric', 'value'];
comparisonData: ComparisonRow[] = [];

transitionColumns: string[] = ['from', 'to', 'fromEmotion', 'toEmotion'];
transitionData: TransitionRow[] = [];
```

**ngOnInit - загрузка и трансформация:**
```typescript
ngOnInit(): void {
  this.uuid = this.route.snapshot.paramMap.get('uuid') || '';

  this.dataService.getByUuid(this.uuid).subscribe(report => {
    this.item = report || null;
    this.notFound = !this.item;
    this.loading = false;

    if (this.item) {
      // Трансформация aiResults в aiResultsData
      const ai = this.item.items.analysis?.aiResults;
      if (ai) {
        this.aiResultsData = [
          {
            name: 'Аффилиативное поведение',
            count: ai.affiliativeBehavior.count,
            totalDuration: ai.affiliativeBehavior.totalDuration,
            averageDuration: ai.affiliativeBehavior.averageDuration
          },
          {
            name: 'Агонистическое поведение',
            count: ai.agonisticBehavior.count,
            totalDuration: ai.agonisticBehavior.totalDuration,
            averageDuration: ai.agonisticBehavior.averageDuration
          }
        ];
      }

      // Аналогично для humanResults, comparison, transitions
    }
  });
}
```

**downloadJson() - экспорт:**
```typescript
downloadJson(): void {
  if (!this.item) return;

  const json = JSON.stringify(this.item, null, 2);
  const blob = new Blob([json], { type: 'application/json' });
  const url = window.URL.createObjectURL(blob);
  const link = document.createElement('a');
  link.href = url;
  link.download = `report-${this.item.id}.json`;
  link.click();
  window.URL.revokeObjectURL(url);
}
```

**Вспомогательные методы:**
```typescript
getStatusLabel(status: string): string {
  const labels: Record<string, string> = {
    'pending': 'Ожидание',
    'processing': 'Обработка',
    'ready': 'Готов',
    'failed': 'Ошибка'
  };
  return labels[status] || status;
}

getEmotionLabel(emotion: string): string {
  const labels: Record<string, string> = {
    'anger': 'Гнев',
    'disgust': 'Отвращение',
    'fear': 'Страх',
    'happiness': 'Счастье',
    'sadness': 'Грусть',
    'surprise': 'Удивление',
    'neutral': 'Нейтральность'
  };
  return labels[emotion] || emotion;
}
```

**Проверка наличия паттернов:**
```typescript
hasAffiliativePatterns(r: any): boolean {
  return r.items?.behaviorPatterns?.affiliative &&
         this.countEnabledPatterns(r.items.behaviorPatterns.affiliative) > 0;
}

countEnabledPatterns(complex: any): number {
  if (!complex) return 0;
  let count = 0;

  // Action Units
  if (complex.mimicFeatures?.actionUnits) {
    count += complex.mimicFeatures.actionUnits.filter((au: any) => au.enabled).length;
  }

  // Emotions
  if (complex.mimicFeatures?.emotions) {
    count += complex.mimicFeatures.emotions.filter((e: any) => e.enabled).length;
  }

  // Gestures
  if (complex.gestureFeatures?.categories) {
    count += complex.gestureFeatures.categories.filter((g: any) => g.enabled).length;
  }

  // Pose features
  if (complex.poseFeatures?.skeleton) count++;
  if (complex.poseFeatures?.head?.bbox) count++;
  if (complex.poseFeatures?.head?.angles) count++;

  return count;
}
```

---

### detail.component.html

**Расположение:** `/src/app/pages/report/detail/detail.component.html`

**Размер:** ~200+ строк

**Назначение:** Шаблон детального просмотра

**Структура:**

1. **Header с кнопками:**
```html
<div class="report__header">
  <h1 class="report__title">{{ item.name }}</h1>
  <div>
    <button mat-button (click)="back()">Назад</button>
    <button mat-button (click)="downloadJson()">Скачать JSON</button>
  </div>
</div>
```

2. **Метаданные:**
```html
<div class="meta">
  <div class="meta__item">
    <span>ID:</span>
    <strong>{{ item.id }}</strong>
  </div>
  <div class="meta__item">
    <span>Тип:</span>
    <strong>{{ getTypeLabel(item.items.reportType) }}</strong>
  </div>
  <div class="meta__item">
    <span>Статус:</span>
    <span [class]="'status-badge status-' + item.status">
      {{ getStatusLabel(item.status) }}
    </span>
  </div>
</div>
```

3. **Условное отображение по статусу:**
```html
<div *ngIf="item.status === 'pending' || item.status === 'processing'" class="status-info">
  <mat-icon [class]="'status-icon ' + item.status">
    {{ item.status === 'pending' ? 'hourglass_empty' : 'sync' }}
  </mat-icon>
  <div class="status-content">
    <h3>{{ item.status === 'pending' ? 'Ожидание обработки' : 'Обработка' }}</h3>
    <p>{{ item.status === 'pending' ?
          'Отчёт создан и ожидает начала анализа' :
          'Идёт генерация анализа поведенческих реакций' }}</p>
  </div>
</div>
```

4. **Таблицы результатов:**
```html
<div *ngIf="item.status === 'ready' && item.items.analysis">
  <h3>Результаты нейросети</h3>
  <table mat-table [dataSource]="aiResultsData">
    <ng-container matColumnDef="name">
      <th mat-header-cell *matHeaderCellDef>Тип поведения</th>
      <td mat-cell *matCellDef="let row">{{ row.name }}</td>
    </ng-container>
    <!-- другие колонки -->
  </table>
</div>
```

5. **Expansion panels для паттернов:**
```html
<mat-expansion-panel *ngIf="hasAffiliativePatterns(item)">
  <mat-expansion-panel-header>
    <mat-panel-title>Аффилиативное поведение</mat-panel-title>
  </mat-expansion-panel-header>
  <!-- содержимое панели -->
</mat-expansion-panel>
```

---

### detail.component.css

**Расположение:** `/src/app/pages/report/detail/detail.component.css`

**Размер:** ~137 строк

**Назначение:** Стили для детального просмотра

**Ключевые стили:**

1. **Layout:**
```css
.report {
  max-width: 1100px;
  margin: 0 auto;
  padding: 16px;
}

.report__header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 12px;
}
```

2. **Grid для метаданных:**
```css
.meta {
  display: grid;
  grid-template-columns: repeat(3, minmax(200px, 1fr));
  gap: 10px 16px;
}

.meta__item {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 8px;
  align-items: center;
}
```

3. **Status блок:**
```css
.status-info {
  background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
  border-left: 4px solid #6c757d;
}

.status-icon.processing {
  color: #17a2b8;
  animation: spin 2s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}
```

4. **Responsive:**
```css
@media (max-width: 900px) {
  .meta {
    grid-template-columns: 1fr 1fr;
  }
  .grid-2 {
    grid-template-columns: 1fr;
  }
}
```

---

## Wizard Component (wizard/)

### wizard.component.ts

**Расположение:** `/src/app/pages/report/wizard/wizard.component.ts`

**Размер:** ~340 строк

**Назначение:** Многошаговый мастер создания отчета

**Интерфейс для UI:**
```typescript
interface InterviewRow {
  uuid: string;
  title: string;
  interviewer: string;
  status: string;
}
```

**Свойства:**
```typescript
basicInfoForm: FormGroup;
interviewSelectionForm: FormGroup;
behaviorPatternsForm: FormGroup;

reportUuid = crypto.randomUUID();
reportId = '';

readonly schema = addReportSchema;

interviews: InterviewRow[] = [];
interviewSelection = new SelectionModel<InterviewRow>(true, []);
displayedColumns: string[] = ['select', 'title', 'interviewer', 'status'];

behaviorPatterns: any = behaviorPatternsData;
```

**Constructor - инициализация форм:**
```typescript
constructor(...) {
  this.basicInfoForm = this.buildFormFromSchema(addReportSchema);

  this.interviewSelectionForm = this.fb.group({
    selectedInterviews: [[], Validators.required]
  });

  this.behaviorPatternsForm = this.fb.group({
    patterns: [JSON.parse(JSON.stringify(behaviorPatternsData))]
  });
}
```

**buildFormFromSchema - генерация формы из схемы:**
```typescript
private buildFormFromSchema(schema: any): FormGroup {
  const formConfig: any = {};
  const props = schema.properties || {};

  for (const key in props) {
    const field = props[key];
    const defaultValue = field.default !== undefined ? field.default : '';
    const validators = [];

    if (schema.required && schema.required.includes(key)) {
      validators.push(Validators.required);
    }

    if (field.minLength) {
      validators.push(Validators.minLength(field.minLength));
    }

    formConfig[key] = [defaultValue, validators];
  }

  if (formConfig.subtype) {
    formConfig.reportType = formConfig.subtype;
  }

  return this.fb.group(formConfig);
}
```

**ngOnInit - подписки:**
```typescript
ngOnInit(): void {
  this.generateHumanReadableId();
  this.loadInterviews();

  // Переключение режима выбора
  this.basicInfoForm.get('reportType')?.valueChanges.subscribe(type => {
    this.interviewSelection.clear();
    this.interviewSelectionForm.patchValue({ selectedInterviews: [] });
    this.interviewSelection = new SelectionModel<InterviewRow>(type === 'dataset', []);
  });

  // Синхронизация SelectionModel с FormControl
  this.interviewSelection.changed.subscribe(() => {
    const selectedUuids = this.interviewSelection.selected.map(i => i.uuid);
    this.interviewSelectionForm.patchValue({ selectedInterviews: selectedUuids });
  });
}
```

**loadInterviews - загрузка данных:**
```typescript
loadInterviews(): void {
  this.http.get<InterviewRow[]>('/assets/demo/interviews.json').subscribe({
    next: rows => {
      this.interviews = rows || [];
    },
    error: err => {
      console.warn('[Wizard] Failed to load interviews, using fallback', err);
      this.interviews = [
        { uuid: 'e90dfff4...', title: 'Запись-1', interviewer: 'Иванов', status: 'Запланировано' },
        { uuid: '6b7bf3fb...', title: 'Запись-2', interviewer: 'Петров', status: 'В процессе' },
        { uuid: 'c0b0a5ab...', title: 'Запись-3', interviewer: 'Сидоров', status: 'Готов анализ' }
      ];
    }
  });
}
```

**onSubmit - создание отчета:**
```typescript
onSubmit(): void {
  const allValid =
    this.basicInfoForm.valid &&
    this.interviewSelectionForm.valid &&
    this.behaviorPatternsForm.valid;

  if (allValid) {
    const interviewUuids = this.interviewSelectionForm.value.selectedInterviews;
    const patterns = this.behaviorPatternsForm.value.patterns;
    const createdAt = new Date().toISOString();

    // 1. Создание pending отчета
    const pendingPayload = {
      uuid: this.reportUuid,
      id: this.reportId,
      name: this.basicInfoForm.value.name,
      description: this.basicInfoForm.value.description || '',
      type: 'report',
      subtype: this.basicInfoForm.value.reportType,
      status: 'pending',
      enabled: this.basicInfoForm.value.enabled !== false,
      items: {
        reportType: this.basicInfoForm.value.reportType,
        interviewUuids: interviewUuids,
        stage: 'pending',
        behaviorPatterns: patterns,
        createdAt: createdAt
      },
      meta: {
        owner: 'user',
        createdBy: 'user',
        createdAt: createdAt
      }
    };

    this.reportService.update(pendingPayload as any).subscribe();

    // 2. Асинхронная генерация анализа
    const processingDelay = Math.floor(Math.random() * 3000) + 3000;

    setTimeout(() => {
      this.reportService.generateAnalysisForReport(interviewUuids, patterns).subscribe({
        next: (analysis) => {
          const completedAt = new Date().toISOString();
          const generationDuration = Math.floor(
            (new Date(completedAt).getTime() - new Date(createdAt).getTime()) / 1000
          );

          const readyPayload = {
            ...pendingPayload,
            status: 'ready',
            items: {
              ...pendingPayload.items,
              stage: 'ready',
              analysis: analysis,
              completedAt: completedAt,
              generationDuration: generationDuration
            },
            meta: {
              ...pendingPayload.meta,
              modifiedAt: completedAt
            }
          };

          this.reportService.update(readyPayload as any).subscribe();
        },
        error: (err) => {
          console.error('[Wizard] Failed to generate analysis:', err);
        }
      });
    }, processingDelay);

    // 3. Немедленная навигация
    this.router.navigate(['/report/list']);
  } else {
    this.basicInfoForm.markAllAsTouched();
    this.interviewSelectionForm.markAllAsTouched();
    this.behaviorPatternsForm.markAllAsTouched();
  }
}
```

**Selection методы:**
```typescript
isAllSelected(): boolean {
  const numSelected = this.interviewSelection.selected.length;
  const numRows = this.interviews.length;
  return numSelected === numRows;
}

masterToggle(): void {
  if (this.isAllSelected()) {
    this.interviewSelection.clear();
  } else {
    this.interviews.forEach(row => this.interviewSelection.select(row));
  }
}

toggleRow(row: InterviewRow): void {
  if (!this.interviewSelection.isMultipleSelection()) {
    this.interviewSelection.clear();
    this.interviewSelection.select(row);
  } else {
    this.interviewSelection.toggle(row);
  }
}
```

**Toggle методы для паттернов:**
```typescript
toggleActionUnit(complexType: 'affiliative' | 'agonistic', index: number): void {
  const patterns = this.behaviorPatternsForm.value.patterns;
  patterns[complexType].mimicFeatures.actionUnits[index].enabled =
    !patterns[complexType].mimicFeatures.actionUnits[index].enabled;
  this.behaviorPatternsForm.patchValue({ patterns });
}

toggleEmotion(complexType: 'affiliative' | 'agonistic', index: number): void {
  const patterns = this.behaviorPatternsForm.value.patterns;
  patterns[complexType].mimicFeatures.emotions[index].enabled =
    !patterns[complexType].mimicFeatures.emotions[index].enabled;
  this.behaviorPatternsForm.patchValue({ patterns });
}
```

---

### wizard.component.html

**Расположение:** `/src/app/pages/report/wizard/wizard.component.html`

**Размер:** ~200+ строк

**Назначение:** Шаблон многошагового мастера

**Структура Stepper:**
```html
<mat-stepper linear #stepper>
  <mat-step [stepControl]="basicInfoForm" label="Основная информация">
    <!-- Шаг 1 -->
  </mat-step>

  <mat-step [stepControl]="interviewSelectionForm" label="Выбор интервью">
    <!-- Шаг 2 -->
  </mat-step>

  <mat-step [stepControl]="behaviorPatternsForm" label="Паттерны поведения">
    <!-- Шаг 3 -->
  </mat-step>

  <mat-step label="Подтверждение">
    <!-- Шаг 4 - сводка -->
  </mat-step>
</mat-stepper>
```

**Шаг 1 - Основная информация:**
```html
<form [formGroup]="basicInfoForm">
  <mat-form-field>
    <mat-label>Название отчёта</mat-label>
    <input matInput formControlName="name" required>
  </mat-form-field>

  <mat-form-field>
    <mat-label>Тип отчёта</mat-label>
    <mat-select formControlName="reportType" required>
      <mat-option value="single">Одиночный</mat-option>
      <mat-option value="dataset">Датасет</mat-option>
    </mat-select>
  </mat-form-field>
</form>
```

**Шаг 2 - Выбор интервью:**
```html
<table mat-table [dataSource]="interviews">
  <ng-container matColumnDef="select">
    <th mat-header-cell *matHeaderCellDef>
      <mat-checkbox
        *ngIf="isDatasetReport"
        (change)="$event ? masterToggle() : null"
        [checked]="interviewSelection.hasValue() && isAllSelected()">
      </mat-checkbox>
    </th>
    <td mat-cell *matCellDef="let row">
      <mat-checkbox
        (click)="$event.stopPropagation()"
        (change)="$event ? toggleRow(row) : null"
        [checked]="interviewSelection.isSelected(row)">
      </mat-checkbox>
    </td>
  </ng-container>
  <!-- другие колонки -->
</table>
```

**Шаг 3 - Паттерны:**
```html
<mat-expansion-panel>
  <mat-expansion-panel-header>
    <mat-panel-title>Аффилиативное поведение</mat-panel-title>
  </mat-expansion-panel-header>

  <div *ngFor="let au of behaviorPatterns.affiliative.mimicFeatures.actionUnits; let i = index">
    <mat-checkbox
      [checked]="au.enabled"
      (change)="toggleActionUnit('affiliative', i)">
      {{ au.displayName }}
    </mat-checkbox>
  </div>
</mat-expansion-panel>
```

**Шаг 4 - Сводка:**
```html
<app-wizard-summary [items]="summaryItems"></app-wizard-summary>

<div>
  <button mat-button matStepperPrevious>Назад</button>
  <button mat-raised-button color="primary" (click)="onSubmit()">Создать</button>
</div>
```

---

### wizard.component.css

**Расположение:** `/src/app/pages/report/wizard/wizard.component.css`

**Размер:** ~50 строк

**Назначение:** Стили для мастера

**Ключевые стили:**
```css
.wizard-container {
  max-width: 1000px;
  margin: 20px auto;
  padding: 20px;
}

.form-field-full {
  width: 100%;
  margin-bottom: 16px;
}

.pattern-section {
  margin: 16px 0;
}

.checkbox-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 12px;
}

.stepper-buttons {
  display: flex;
  gap: 12px;
  margin-top: 16px;
}
```

---

## Editor Component (editor/)

### editor.component.ts

**Расположение:** `/src/app/pages/report/editor/editor.component.ts`

**Размер:** ~212 строк

**Назначение:** Компонент редактирования отчета (альтернативный интерфейс)

**Интерфейс:**
```typescript
interface ReportData {
  uuid?: string | null;
  subject: string;
  interviewer: string;
  date: string;
  score?: number | null;
  status: 'draft' | 'in_review' | 'approved' | 'rejected' | '';
  summary?: string;
  tags?: string;
}
```

**Свойства:**
```typescript
public uuid: string | null = null;
stepOneForm: FormGroup;
stepTwoForm: FormGroup;
private loadedSnapshot: ReportData | null = null;
public readonly statusOptions: Array<ReportData['status']> = [
  'draft', 'in_review', 'approved', 'rejected'
];
```

**Constructor:**
```typescript
constructor(...) {
  this.stepOneForm = this.fb.group({
    subject: ['', [Validators.required]],
    interviewer: ['', [Validators.required]],
    date: [null, [Validators.required]]
  });

  this.stepTwoForm = this.fb.group({
    score: [null, [Validators.min(0), Validators.max(100)]],
    status: ['', [Validators.required]],
    summary: [''],
    tags: ['']
  });
}
```

**canSave getter:**
```typescript
get canSave(): boolean {
  return this.stepOneForm.valid && this.stepTwoForm.valid && this.hasChanges();
}
```

**hasChanges - отслеживание изменений:**
```typescript
private hasChanges(): boolean {
  if (!this.loadedSnapshot) return true;
  const current = this.buildNormalized();
  return JSON.stringify(current) !== JSON.stringify(this.loadedSnapshot);
}
```

**save - сохранение:**
```typescript
async save(): Promise<void> {
  if (!(this.stepOneForm.valid && this.stepTwoForm.valid)) {
    this.stepOneForm.markAllAsTouched();
    this.stepTwoForm.markAllAsTouched();
    return;
  }
  const payload = this.buildNormalized();
  console.log('Report save:', payload);
  this.loadedSnapshot = { ...payload };
  this.stepOneForm.markAsPristine();
  this.stepTwoForm.markAsPristine();
}
```

**resetToLoaded - откат изменений:**
```typescript
async resetToLoaded(): Promise<void> {
  if (!this.loadedSnapshot) {
    this.stepOneForm.reset({ subject: '', interviewer: '', date: null });
    this.stepTwoForm.reset({ score: null, status: '', summary: '', tags: '' });
  } else {
    const d = this.loadedSnapshot;
    this.stepOneForm.reset({
      subject: d.subject ?? '',
      interviewer: d.interviewer ?? '',
      date: d.date ? new Date(d.date) : null
    });
    this.stepTwoForm.reset({
      score: d.score ?? null,
      status: d.status ?? '',
      summary: d.summary ?? '',
      tags: d.tags ?? ''
    });
  }
  this.stepOneForm.markAsPristine();
  this.stepTwoForm.markAsUntouched();
}
```

**loadByUuid - mock загрузчик:**
```typescript
private async loadByUuid(uuid: string): Promise<ReportData | null> {
  const MOCKS: Record<string, ReportData> = {
    '11111111-1111-1111-1111-111111111111': {
      uuid,
      subject: 'Initial Subject',
      interviewer: 'Alice',
      date: new Date('2024-01-15').toISOString(),
      score: 85,
      status: 'in_review',
      summary: 'Initial summary',
      tags: 'alpha,beta'
    }
  };
  return new Promise(resolve =>
    setTimeout(() => resolve(MOCKS[uuid] ?? null), 300)
  );
}
```

**Особенности:**
- Двухшаговая форма
- Snapshot для отката изменений
- Валидация score (0-100)
- Mock данные для демо

---

## JSON Data Files (json-datas/)

### demo.json

**Расположение:** `/src/app/pages/report/json-datas/demo.json`

**Размер:** ~400+ строк

**Назначение:** Статические demo данные отчетов

**Структура:**
```json
{
  "units": [
    {
      "uuid": "rpt-550e8400-e29b-41d4-a716-446655440001",
      "id": "RPT-001",
      "name": "Отчёт по интервью Иванова И.И.",
      "description": "Детальный анализ поведенческих реакций",
      "type": "report",
      "subtype": "single",
      "status": "ready",
      "enabled": true,
      "items": {
        "reportType": "single",
        "interviewUuids": ["e90dfff4-cd6c-467b-8ead-3d443661ddde"],
        "stage": "ready",
        "generationDuration": 3245,
        "behaviorPatterns": { ... },
        "analysis": { ... }
      }
    }
  ]
}
```

---

### behavior-patterns.json

**Расположение:** `/src/app/pages/report/json-datas/behavior-patterns.json`

**Размер:** ~200 строк

**Назначение:** Шаблон паттернов поведения для wizard

**Структура:**
```json
{
  "affiliative": {
    "mimicFeatures": {
      "motorUnits": [
        {"name": "browRaiser", "displayName": "Поднятие брови", "enabled": true},
        {"name": "mouthSmile", "displayName": "Улыбка", "enabled": true}
      ],
      "emotions": [
        {"name": "joy", "displayName": "Радость", "enabled": true}
      ]
    },
    "poseFeatures": {
      "skeleton": false,
      "head": {"bbox": true, "angles": true}
    },
    "gestureFeatures": {
      "categories": [
        {"name": "handOpen", "displayName": "Открытая ладонь", "enabled": true}
      ]
    }
  },
  "agonistic": { ... }
}
```

---

### analysis-*.json

**Файлы:**
- analysis-e90dfff4.json
- analysis-6b7bf3fb.json
- analysis-c0b0a5ab.json

**Назначение:** Mock результаты анализа для каждого интервью

**Структура:**
```json
{
  "aiResults": {
    "affiliativeBehavior": {
      "reactionName": "Affiliative",
      "count": 8,
      "totalDuration": 95,
      "averageDuration": 11.875
    },
    "agonisticBehavior": { ... }
  },
  "humanResults": { ... },
  "comparison": {
    "falsePositivesAI": 2,
    "falsePositivesHuman": 1,
    "truePositivesAIMissed": 1,
    "truePositivesHumanMissed": 0,
    "summary": "Mock comparison results"
  }
}
```

---

### rawdata-*.json

**Файлы:**
- rawdata-e90dfff4.json
- rawdata-6b7bf3fb.json
- rawdata-c0b0a5ab.json

**Назначение:** Raw данные интервью

**Структура:** Большие JSON с временными рядами эмоций, Action Units и т.д.

---

### emotion-data-sample.json

**Расположение:** `/src/app/pages/report/json-datas/emotion-data-sample.json`

**Назначение:** Пример данных эмоций для разработки

**Структура:**
```json
{
  "timeSeries": {
    "frame": [0, 1, 2, ...],
    "anger": [0.1, 0.2, 0.15, ...],
    "happiness": [0.8, 0.7, 0.75, ...],
    ...
  },
  "summary": {
    "anger": {
      "mean": 0.2,
      "median": 0.15,
      "std": 0.1,
      "min": 0,
      "max": 0.5,
      "peaks": [10, 20]
    },
    ...
  }
}
```

---

## Итоговая статистика

**Всего файлов:** 28

**По типам:**
- TypeScript (.ts): 11 файлов
- HTML (.html): 3 файла
- CSS (.css): 3 файла
- JSON (.json): 9 файлов
- Spec (.spec.ts): 2 файла (не документированы)

**По компонентам:**
- Сервисы: 3 файла
- JSON Schemas: 3 файла
- List компонент: 3 файла (ts + html + css)
- Detail компонент: 3 файла (ts + html + css)
- Wizard компонент: 3 файла (ts + html + css)
- Editor компонент: 3 файла (ts + html + css)
- JSON data: 9 файлов

**Общий объем кода:** ~2500+ строк TypeScript, ~600+ строк HTML, ~200+ строк CSS

## Взаимосвязи файлов

```
data.service.ts
    ↓
api.service.ts + demo.service.ts
    ↓
demo.json + analysis-*.json
    ↓
Компоненты (list, detail, wizard, editor)
    ↓
Схемы (add-report.schema.ts и др.)
    ↓
behavior-patterns.json
```

Все компоненты используют data.service.ts как единую точку входа для работы с данными отчетов.
