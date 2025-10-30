# Пофайловая документация с ключевыми частями кода

## Обзор

Справочник по всем ключевым файлам раздела отчетов с объяснением важных частей кода.

## Структура директорий

```
src/app/
├── schemas/
│   ├── schema.json                    # Базовая схема Item и MetaBase
│   └── report-schema.json             # Схема отчетов
├── models/
│   ├── model.ts                       # Базовые интерфейсы
│   └── report.model.ts                # Интерфейсы отчетов
├── services/
│   └── schema-resolver.ts             # Разрешение $ref в схемах
└── pages/
    └── report/
        ├── data.service.ts            # Фасад для данных
        ├── api.service.ts             # API сервис
        ├── demo.service.ts            # Demo сервис
        ├── json-schemas/              # Схемы для форм
        │   ├── add-report.schema.ts
        │   ├── update-report.schema.ts
        │   └── delete-report.schema.ts
        ├── list/                      # Компонент списка
        │   ├── list.component.ts
        │   ├── list.component.html
        │   └── list.component.css
        ├── detail/                    # Компонент детального просмотра
        │   ├── detail.component.ts
        │   ├── detail.component.html
        │   └── detail.component.css
        └── wizard/                    # Компонент создания
            ├── wizard.component.ts
            ├── wizard.component.html
            └── wizard.component.css
```

---

## Схемы (schemas/)

### schema.json

**Расположение:** `/src/app/schemas/schema.json`

**Назначение:** Универсальная базовая схема для всех сущностей

**Ключевые части:**

#### MetaBase - расширяемые метаданные

```json
"MetaBase": {
  "type": "object",
  "properties": {
    "owner": { "type": "string" },
    "createdAt": { "type": "string", "format": "date-time" },
    "modifiedAt": { "type": "string", "format": "date-time" }
  },
  "required": ["createdAt"],
  "additionalProperties": true
}
```

**Ключевой момент:** `"additionalProperties": true` позволяет добавлять произвольные поля (fs, storage_path, db и т.д.)

#### Item - рекурсивная структура

```json
"items": {
  "oneOf": [
    {
      "type": "array",
      "items": { "$ref": "#/definitions/Item" }
    },
    {
      "type": "object"
    }
  ]
}
```

**Ключевой момент:** `oneOf` с `$ref` на себя создает рекурсию - Item может содержать массив Item.

---

### report-schema.json

**Расположение:** `/src/app/schemas/report-schema.json`

**Назначение:** Специализация схемы для отчетов

**Ключевые части:**

#### Наследование через allOf

```json
"Report": {
  "allOf": [
    { "$ref": "schema.json#/definitions/Item" },
    {
      "properties": {
        "type": { "const": "report" },
        "items": { "$ref": "#/definitions/ReportData" }
      }
    }
  ]
}
```

**Ключевой момент:**
- `allOf` объединяет схемы
- `"const": "report"` фиксирует значение type
- `items` переопределяется на конкретный тип ReportData

---

## Модели (models/)

### model.ts

**Расположение:** `/src/app/models/model.ts`

**Назначение:** Базовые TypeScript интерфейсы

**Ключевые части:**

#### Index signature для расширяемости

```typescript
export interface MetaBase {
  owner?: string;
  createdAt: string;
  modifiedAt?: string;
  [key: string]: any;  // ← Ключевой момент
}
```

**Объяснение:** `[key: string]: any` позволяет добавлять любые поля динамически.

#### Гибкий тип items

```typescript
export interface Item {
  uuid: string;
  id: string;
  name: string;
  type: string;
  subtype: string;
  status: string;
  items?: any;  // ← Ключевой момент
  meta?: MetaBase;
  [key: string]: any;
}
```

**Объяснение:** `items?: any` соответствует Python `Any` - максимальная гибкость, может быть Item[] или кастомный объект.

---

### report.model.ts

**Расположение:** `/src/app/models/report.model.ts`

**Назначение:** Специфичные интерфейсы для отчетов

**Ключевые части:**

#### Переопределение через extends

```typescript
export interface Report extends Item {
  type: 'report';  // ← literal type
  subtype: 'single' | 'dataset';  // ← union type
  status: 'pending' | 'processing' | 'ready' | 'failed';
  items: ReportData;  // ← конкретный тип вместо any
}
```

**Объяснение:**
- `extends Item` - наследует все поля
- `type: 'report'` - сужает тип от `string` до конкретного значения
- `items: ReportData` - сужает тип от `any` до структуры

#### Вложенные optional поля

```typescript
export interface ReportData {
  reportType: ReportType;
  interviewUuids: string[];
  stage: ReportStage;
  behaviorPatterns: BehaviorPatterns;
  analysis?: {  // ← inline тип
    aiResults?: AnalysisResults;
    humanResults?: AnalysisResults;
    comparison?: ComparisonResults;
  };
  createdAt: string;
  completedAt?: string;
}
```

**Объяснение:** Цепочка опциональных полей: `report.items.analysis?.aiResults?.affiliativeBehavior`

---

## Сервисы

### schema-resolver.ts

**Расположение:** `/src/app/services/schema-resolver.ts`

**Назначение:** Разрешение $ref ссылок в JSON Schema

**Ключевые части:**

#### Реестр схем

```typescript
const schemas: Record<string, any> = {
  'schema.json': schemaJson,
  'report-schema.json': reportSchemaJson
};
```

**Объяснение:** Централизованный доступ к загруженным схемам.

#### Парсинг и навигация по пути

```typescript
export function resolveRef(ref: string): any {
  const [schemaFile, path] = ref.split('#');
  const schema = schemas[schemaFile];
  const parts = path.split('/').filter(p => p.length > 0);
  let result: any = schema;
  for (const part of parts) {
    if (result && typeof result === 'object' && part in result) {
      result = result[part];
    } else {
      return null;
    }
  }
  return result;
}
```

**Ключевой момент:** Итеративный обход объекта по частям пути.

**Пример:**
```typescript
resolveRef('schema.json#/definitions/Item/properties/name')
// Шаги:
// 1. schemas['schema.json']
// 2. .definitions
// 3. .Item
// 4. .properties
// 5. .name
// Результат: { "type": "string" }
```

---

### data.service.ts

**Расположение:** `/src/app/pages/report/data.service.ts`

**Назначение:** Фасад, выбор между API и Demo

**Ключевые части:**

#### Паттерн Fallback

```typescript
getAll(): Observable<Report[]> {
  if (this.dataSource.shouldUseApi()) {
    return this.apiService.getAll().pipe(
      catchError(err => {
        console.warn('[ReportDataService] API failed, fallback to demo:', err);
        return this.demoService.getAll();
      })
    );
  }
  return this.demoService.getAll();
}
```

**Ключевой момент:** `catchError` автоматически переключается на Demo при ошибке API.

**Логика:**
```
API успех → Observable<Report[]> от API
    ↓
API ошибка → catchError → Observable<Report[]> от Demo
```

---

### api.service.ts

**Расположение:** `/src/app/pages/report/api.service.ts`

**Назначение:** HTTP запросы к backend

**Ключевые части:**

#### Generic HTTP методы

```typescript
getAll(): Observable<Report[]> {
  return this.http.get<Report[]>(this.getApiUrl('/reports')).pipe(
    catchError(err => {
      console.error('[ReportApiService] getAll failed:', err);
      throw err;
    })
  );
}

create(report: Partial<Report>): Observable<Report> {
  return this.http.post<Report>(this.getApiUrl('/reports'), report).pipe(
    catchError(err => {
      console.error('[ReportApiService] create failed:', err);
      throw err;
    })
  );
}
```

**Ключевой момент:** Generic типы `<Report[]>` и `<Report>` обеспечивают type safety.

---

### demo.service.ts

**Расположение:** `/src/app/pages/report/demo.service.ts`

**Назначение:** Локальные данные с localStorage

**Ключевые части:**

#### BehaviorSubject для реактивности

```typescript
private readonly base: Report[] = (demo as ReportList).units ?? [];
private readonly subject = new BehaviorSubject<Report[]>(this.mergeOverrides(this.base));

getAll(): Observable<Report[]> {
  return this.subject.asObservable();
}
```

**Ключевой момент:** `BehaviorSubject` хранит состояние и эмитит обновления всем подписчикам.

#### Merge с overrides

```typescript
private mergeOverrides(base: Report[]): Report[] {
  const overrides: Record<string, Report> = this.loadOverrides();
  if (!overrides || Object.keys(overrides).length === 0)
    return base.map(x => ({ ...x }));
  return base.map(src => ({
    ...src,
    ...(overrides[src.uuid] ?? {})
  }));
}
```

**Ключевой момент:** Spread operator применяет overrides поверх base.

**Логика:**
```
base: { uuid: "1", name: "Report", status: "pending" }
overrides: { "1": { status: "ready" } }
result: { uuid: "1", name: "Report", status: "ready" }
```

#### Персистентность через localStorage

```typescript
private saveOverrides(list: Report[]) {
  const map: Record<string, Report> = {};
  for (const s of list) map[s.uuid] = s;
  localStorage.setItem(this.storageKey, JSON.stringify(map));
}
```

**Ключевой момент:** Каждое изменение сохраняется в localStorage для персистентности между сеансами.

---

## JSON Schemas для форм

### add-report.schema.ts

**Расположение:** `/src/app/pages/report/json-schemas/add-report.schema.ts`

**Назначение:** Схема для формы создания отчета

**Ключевые части:**

#### Извлечение свойств из JSON Schema

```typescript
import reportSchemaJson from '../../../schemas/report-schema.json';
import { resolveRef } from '../../../services/schema-resolver';

const reportDef = reportSchemaJson.definitions.Report.allOf[1].properties;
const ref = reportSchemaJson.definitions.Report.allOf[0].$ref;
const baseProps = resolveRef(ref + '/properties');
```

**Ключевой момент:**
- `allOf[0]` - ссылка на Item (базовая схема)
- `allOf[1]` - специфичные поля Report
- `resolveRef()` разрешает $ref

#### Композиция схемы для UI

```typescript
export const addReportSchema = {
  title: "Create Report",
  type: "object",
  properties: {
    name: {
      ...baseProps['name'],
      title: "Report Name",
      minLength: 3
    },
    subtype: {
      ...reportDef['subtype'],
      type: "select",
      title: "Report Type",
      default: "single"
    }
  },
  required: ["name", "subtype"]
};
```

**Ключевой момент:** Spread operator копирует поля из JSON Schema и добавляет UI-специфичные поля (title, default).

---

## Компоненты

### list.component.ts

**Расположение:** `/src/app/pages/report/list/list.component.ts`

**Назначение:** Список отчетов с сортировкой

**Ключевые части:**

#### Подписка на данные

```typescript
ngOnInit(): void {
  this.dataService.getAll().subscribe(reports => {
    this.originalData = reports;
    this.applySort();
  });
}
```

**Ключевой момент:** Одна подписка загружает данные и обновляется при изменениях через BehaviorSubject.

#### Immutable сортировка

```typescript
private applySort(): void {
  if (!this.sort || !this.sort.active || this.sort.direction === '') {
    this.dataSource = [...this.originalData];
    return;
  }
  this.dataSource = [...this.originalData].sort((a, b) => {
    // логика сортировки
  });
}
```

**Ключевой момент:** `[...this.originalData]` создает копию, сохраняя оригинал неизменным.

#### Доступ к вложенным полям

```typescript
if (active === 'reportType') {
  valA = a.items.reportType;
  valB = b.items.reportType;
} else if (active === 'interviewCount') {
  valA = a.items.interviewUuids?.length || 0;
  valB = b.items.interviewUuids?.length || 0;
}
```

**Ключевой момент:** Некоторые поля таблицы находятся внутри `items`, требуется специальная обработка.

---

### detail.component.ts

**Расположение:** `/src/app/pages/report/detail/detail.component.ts`

**Назначение:** Детальный просмотр отчета

**Ключевые части:**

#### Извлечение параметра из URL

```typescript
ngOnInit(): void {
  this.uuid = this.route.snapshot.paramMap.get('uuid') || '';

  this.dataService.getByUuid(this.uuid).subscribe(report => {
    this.item = report || null;
    this.notFound = !this.item;
    this.loading = false;
    // ...
  });
}
```

**Ключевой момент:** `route.snapshot.paramMap` извлекает параметры из URL `/report/{uuid}`.

#### Трансформация для таблиц

```typescript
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
```

**Ключевой момент:** Преобразование вложенной структуры `AnalysisResults` в плоский массив `BehaviorRow[]` для таблицы.

#### Программное скачивание JSON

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

**Ключевой момент:** Создание Blob → Object URL → программный клик → очистка URL.

---

### wizard.component.ts

**Расположение:** `/src/app/pages/report/wizard/wizard.component.ts`

**Назначение:** Мастер создания отчета

**Ключевые части:**

#### Генерация формы из схемы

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

  return this.fb.group(formConfig);
}
```

**Ключевой момент:** Автоматическая генерация Angular формы из JSON Schema с валидаторами.

#### SelectionModel для выбора

```typescript
interviewSelection = new SelectionModel<InterviewRow>(true, []);

this.basicInfoForm.get('reportType')?.valueChanges.subscribe(type => {
  this.interviewSelection.clear();
  this.interviewSelection = new SelectionModel<InterviewRow>(type === 'dataset', []);
});
```

**Ключевой момент:**
- `new SelectionModel(true, [])` - множественный выбор (для dataset)
- `new SelectionModel(false, [])` - одиночный выбор (для single)

#### Асинхронное создание отчета

```typescript
onSubmit(): void {
  // 1. Создание в статусе pending
  this.reportService.update(pendingPayload as any).subscribe();

  // 2. Задержка для имитации обработки
  setTimeout(() => {
    // 3. Генерация анализа
    this.reportService.generateAnalysisForReport(interviewUuids, patterns).subscribe({
      next: (analysis) => {
        // 4. Обновление в статусе ready
        this.reportService.update(readyPayload as any).subscribe();
      }
    });
  }, processingDelay);

  // 5. Немедленная навигация
  this.router.navigate(['/report/list']);
}
```

**Ключевой момент:** Optimistic UI - пользователь сразу видит pending отчет, обновление происходит в фоне.

---

## Шаблоны (HTML)

### list.component.html

**Ключевые части:**

#### Material Table с сортировкой

```html
<table mat-table [dataSource]="dataSource" matSort class="mat-elevation-z1 full-width">
  <ng-container matColumnDef="name">
    <th mat-header-cell *matHeaderCellDef mat-sort-header="name">Название</th>
    <td mat-cell *matCellDef="let row">{{ row.name }}</td>
  </ng-container>
</table>
```

**Ключевой момент:**
- `matSort` - директива для сортировки
- `mat-sort-header="name"` - сортируемый заголовок
- `*matCellDef="let row"` - шаблон для каждой строки

#### Условное отображение

```html
<td mat-cell *matCellDef="let row">
  {{ row.items.reportType === 'single' ? 'Одиночный' : 'Датасет' }}
</td>
```

**Ключевой момент:** Тернарный оператор в шаблоне для условного вывода.

#### Event.stopPropagation()

```html
<button mat-icon-button (click)="$event.stopPropagation(); onView(row)">
  <mat-icon>visibility</mat-icon>
</button>
```

**Ключевой момент:** Предотвращает всплытие клика к родительскому элементу (tr с обработчиком openDetails).

---

### wizard.component.html

**Ключевые части:**

#### Material Stepper

```html
<mat-stepper linear #stepper>
  <mat-step [stepControl]="basicInfoForm" label="Основная информация">
    <!-- форма -->
  </mat-step>
  <mat-step [stepControl]="interviewSelectionForm" label="Выбор интервью">
    <!-- таблица выбора -->
  </mat-step>
  <mat-step [stepControl]="behaviorPatternsForm" label="Паттерны поведения">
    <!-- настройки паттернов -->
  </mat-step>
  <mat-step label="Подтверждение">
    <!-- сводка -->
  </mat-step>
</mat-stepper>
```

**Ключевой момент:**
- `linear` - последовательное прохождение
- `[stepControl]` - связь с FormGroup для валидации

#### Selection с checkbox

```html
<table mat-table [dataSource]="interviews">
  <ng-container matColumnDef="select">
    <th mat-header-cell *matHeaderCellDef>
      <mat-checkbox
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
</table>
```

**Ключевой момент:**
- `masterToggle()` - выбрать/снять все
- `toggleRow(row)` - переключить одну строку
- `interviewSelection.isSelected(row)` - проверка выбора

---

## Принципы кодовой базы

1. **Type Safety:**
   - Generic типы для HTTP
   - Строгие интерфейсы
   - Union types для ограничения значений

2. **Immutability:**
   - Spread operator для копирования
   - Не мутируем originalData
   - Новые объекты вместо изменения существующих

3. **Reactive Programming:**
   - Observable для асинхронных операций
   - BehaviorSubject для состояния
   - subscribe для реакции на изменения

4. **Separation of Concerns:**
   - Services - бизнес-логика и данные
   - Components - UI логика
   - Templates - отображение
   - Models - типы данных

5. **DRY (Don't Repeat Yourself):**
   - Схемы переиспользуются через $ref
   - Базовые интерфейсы расширяются
   - Общие утилиты вынесены в сервисы

6. **Error Handling:**
   - catchError для обработки ошибок
   - Fallback на Demo при ошибках API
   - Graceful degradation

7. **Модульность:**
   - Standalone компоненты
   - Инкапсуляция состояния
   - Четкие границы между модулями
