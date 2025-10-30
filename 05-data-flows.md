# Документация по потокам данных и обработке

## Обзор

Документ описывает потоки данных в разделе отчетов: как данные движутся через систему, где и как обрабатываются, какие трансформации происходят.

## Архитектура потоков данных

```
┌─────────────────────────────────────────────────────────┐
│                      Components                          │
│  (ListComponent, DetailComponent, WizardComponent)       │
└────────────────────┬────────────────────────────────────┘
                     │ Observable<Report[]>
                     ▼
┌─────────────────────────────────────────────────────────┐
│              ReportDataService (Facade)                  │
│         Выбор между API и Demo режимом                   │
└──────────┬──────────────────────────────────────────────┘
           │
     ┌─────┴──────┐
     │            │
     ▼            ▼
┌──────────┐  ┌──────────┐
│   API    │  │   Demo   │
│ Service  │  │ Service  │
└────┬─────┘  └────┬─────┘
     │             │
     ▼             ▼
┌──────────┐  ┌──────────┐
│ Backend  │  │localStorage
│   API    │  │   +      │
│          │  │demo.json │
└──────────┘  └──────────┘
```

## Поток 1: Загрузка списка отчетов

### Шаг 1: Компонент инициируется

```typescript
// list.component.ts
ngOnInit(): void {
  this.dataService.getAll().subscribe(reports => {
    this.originalData = reports;
    this.applySort();
  });
}
```

**Событие:** Пользователь открывает страницу `/report/list`

**Действие:**
- Angular создает ListComponent
- Вызывается `ngOnInit()`
- Компонент подписывается на `dataService.getAll()`

### Шаг 2: DataService выбирает источник

```typescript
// data.service.ts
getAll(): Observable<Report[]> {
  if (this.dataSource.shouldUseApi()) {
    return this.apiService.getAll().pipe(
      catchError(err => {
        return this.demoService.getAll();
      })
    );
  }
  return this.demoService.getAll();
}
```

**Логика принятия решения:**

```
┌─────────────────────────┐
│ DataSourceService       │
│ shouldUseApi()          │
│                         │
│ Проверяет:              │
│ - Конфигурация          │
│ - Наличие API endpoint  │
└───────┬─────────────────┘
        │
    ┌───┴────┐
    │        │
    ▼        ▼
  API      Demo
  Mode     Mode
```

**Результат:** Observable<Report[]> независимо от источника

### Шаг 3a: API режим

```typescript
// api.service.ts
getAll(): Observable<Report[]> {
  return this.http.get<Report[]>(this.getApiUrl('/reports')).pipe(
    catchError(err => {
      console.error('[ReportApiService] getAll failed:', err);
      throw err;
    })
  );
}
```

**HTTP запрос:**
```
GET http://localhost:8000/api/reports
Headers:
  Content-Type: application/json
```

**Ответ сервера:**
```json
[
  {
    "uuid": "...",
    "id": "RPT-001",
    "name": "Report",
    "type": "report",
    "subtype": "single",
    "status": "ready",
    "items": { ... }
  },
  ...
]
```

**Обработка ошибки:**

Если HTTP запрос неудачен:
```
HTTP Error → catchError в api.service → throw err
                   ↓
            catchError в data.service → fallback to demo
                   ↓
            demoService.getAll()
```

### Шаг 3b: Demo режим

```typescript
// demo.service.ts
getAll(): Observable<Report[]> {
  return this.subject.asObservable();
}
```

**Источник данных:**

```
demo.json (статический)
    ↓
loadOverrides() из localStorage
    ↓
mergeOverrides() - объединение base + overrides
    ↓
BehaviorSubject<Report[]>
    ↓
Observable<Report[]>
```

**localStorage структура:**

```json
{
  "laboratory-demo-overrides-v1": {
    "uuid-1": { "status": "ready", ... },
    "uuid-2": { "status": "processing", ... }
  }
}
```

**Логика mergeOverrides:**

```typescript
return base.map(src => ({
  ...src,
  ...(overrides[src.uuid] ?? {})
}));
```

Для каждого элемента из base:
1. Копирует базовый объект
2. Ищет переопределения по uuid
3. Применяет переопределения поверх базы

### Шаг 4: Компонент получает данные

```typescript
// list.component.ts
this.dataService.getAll().subscribe(reports => {
  this.originalData = reports;  // сохраняем оригинал
  this.applySort();             // применяем сортировку
});
```

**Трансформация данных:**

```
Observable<Report[]>
    ↓
subscribe callback
    ↓
reports: Report[]
    ↓
this.originalData = reports (копия для сортировки)
    ↓
this.applySort()
    ↓
this.dataSource = отсортированная копия
    ↓
Angular Change Detection
    ↓
Обновление таблицы в UI
```

### Шаг 5: Применение сортировки

```typescript
// list.component.ts
private applySort(): void {
  if (!this.sort || !this.sort.active || this.sort.direction === '') {
    this.dataSource = [...this.originalData];
    return;
  }
  // ...
  this.dataSource = [...this.originalData].sort((a, b) => {
    // логика сортировки
  });
}
```

**Поток:**

```
originalData (неизменяемый)
    ↓
[...originalData] (копия)
    ↓
.sort() (мутирует копию)
    ↓
dataSource (отсортированный)
    ↓
Angular bindingв шаблоне
    ↓
<table [dataSource]="dataSource">
```

**Почему копия:**

Immutability - сохранение оригинала позволяет:
- Сбросить сортировку
- Применить другую сортировку
- Избежать багов с мутацией

## Поток 2: Просмотр детального отчета

### Шаг 1: Навигация

```typescript
// list.component.ts
openDetails(row: Report): void {
  this.router.navigate(['/report', row.uuid]);
}
```

**События:**
- Пользователь кликает на строку таблицы
- Вызывается `openDetails(row)`
- Router переходит на `/report/abc-123-def`

### Шаг 2: Инициализация DetailComponent

```typescript
// detail.component.ts
ngOnInit(): void {
  this.uuid = this.route.snapshot.paramMap.get('uuid') || '';

  this.dataService.getByUuid(this.uuid).subscribe(report => {
    this.item = report || null;
    this.notFound = !this.item;
    this.loading = false;

    if (this.item) {
      // Трансформация для таблиц
    }
  });
}
```

**Извлечение UUID из URL:**

```
URL: /report/abc-123-def
    ↓
ActivatedRoute
    ↓
route.snapshot.paramMap
    ↓
get('uuid') → 'abc-123-def'
```

### Шаг 3: Загрузка одного отчета

**API режим:**

```typescript
// api.service.ts
getByUuid(uuid: string): Observable<Report | undefined> {
  return this.http.get<Report>(this.getApiUrl(`/reports/${uuid}`)).pipe(
    map(report => report || undefined),
    catchError(err => {
      return of(undefined);
    })
  );
}
```

HTTP запрос:
```
GET http://localhost:8000/api/reports/abc-123-def
```

**Demo режим:**

```typescript
// demo.service.ts
getByUuid(uuid: string): Observable<Report | undefined> {
  return new Observable<Report | undefined>(subscriber => {
    const sub = this.subject.subscribe(list => {
      subscriber.next(list.find(s => s.uuid === uuid));
    });
    return () => sub.unsubscribe();
  });
}
```

**Поток:**

```
BehaviorSubject<Report[]>
    ↓
subscribe на subject
    ↓
При каждом обновлении:
    list.find(s => s.uuid === uuid)
    ↓
subscriber.next(найденный report)
    ↓
DetailComponent получает обновления
```

### Шаг 4: Трансформация для отображения

```typescript
// detail.component.ts
if (this.item) {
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
}
```

**Трансформация:**

```
Report.items.analysis.aiResults
    ↓
{
  affiliativeBehavior: ReactionStats,
  agonisticBehavior: ReactionStats
}
    ↓
Преобразование в массив:
[
  { name: 'Аффилиативное', count, totalDuration, averageDuration },
  { name: 'Агонистическое', count, totalDuration, averageDuration }
]
    ↓
BehaviorRow[] для таблицы
    ↓
<table [dataSource]="aiResultsData">
```

**Зачем трансформация:**

- Модель Report оптимизирована для хранения
- BehaviorRow оптимизирован для отображения в таблице
- Разделение concerns: данные vs UI

## Поток 3: Создание нового отчета

### Шаг 1: Заполнение форм

```typescript
// wizard.component.ts
constructor() {
  this.basicInfoForm = this.buildFormFromSchema(addReportSchema);
  this.interviewSelectionForm = this.fb.group({...});
  this.behaviorPatternsForm = this.fb.group({...});
}
```

**Схема → Форма:**

```
addReportSchema (JSON Schema)
    ↓
buildFormFromSchema()
    ↓
Итерация по properties
    ↓
Создание FormConfig
    ↓
FormBuilder.group(formConfig)
    ↓
FormGroup с валидацией
    ↓
Angular связывает с шаблоном
    ↓
<input [formControl]="nameCtrl">
```

### Шаг 2: Валидация

```typescript
// wizard.component.ts
onSubmit(): void {
  const allValid =
    this.basicInfoForm.valid &&
    this.interviewSelectionForm.valid &&
    this.behaviorPatternsForm.valid;

  if (!allValid) {
    this.basicInfoForm.markAllAsTouched();
    // отображение ошибок
    return;
  }
  // продолжение создания
}
```

**Поток валидации:**

```
Пользователь заполняет формы
    ↓
При каждом изменении:
    FormControl.valueChanges
    ↓
    Валидаторы (Validators.required, minLength)
    ↓
    FormControl.errors
    ↓
Клик "Создать"
    ↓
Проверка formGroup.valid
    ↓
Если invalid:
    markAllAsTouched() → отображение ошибок
Если valid:
    Продолжение создания
```

### Шаг 3: Создание в статусе Pending

```typescript
// wizard.component.ts
const pendingPayload = {
  uuid: this.reportUuid,
  id: this.reportId,
  name: this.basicInfoForm.value.name,
  type: 'report',
  status: 'pending',
  items: {
    reportType: this.basicInfoForm.value.reportType,
    interviewUuids: interviewUuids,
    stage: 'pending',
    behaviorPatterns: patterns,
    createdAt: createdAt
  },
  meta: {
    owner: 'user',
    createdAt: createdAt
  }
};

this.reportService.update(pendingPayload as any).subscribe();
```

**Сборка payload:**

```
Данные из форм
    ↓
basicInfoForm.value → name, reportType
interviewSelectionForm.value → selectedInterviews
behaviorPatternsForm.value → patterns
    ↓
Создание структуры Report
    ↓
pendingPayload
    ↓
reportService.update()
    ↓
DataService выбирает источник
    ↓
API или Demo сохраняет отчет
```

**API режим:**

```
HTTP PUT /reports/{uuid}
Body: pendingPayload
    ↓
Backend сохраняет в БД
    ↓
Observable<Report> возвращается
    ↓
subscribe() завершается
```

**Demo режим:**

```
pendingPayload
    ↓
demo.service.update()
    ↓
subject.getValue() - текущий список
    ↓
Поиск по uuid или добавление
    ↓
subject.next(обновленный список)
    ↓
localStorage.setItem()
    ↓
Все подписчики получают обновление
```

### Шаг 4: Асинхронная генерация анализа

```typescript
// wizard.component.ts
const processingDelay = Math.floor(Math.random() * 3000) + 3000;

setTimeout(() => {
  this.reportService.generateAnalysisForReport(interviewUuids, patterns).subscribe({
    next: (analysis) => {
      const readyPayload = {
        ...pendingPayload,
        status: 'ready',
        items: {
          ...pendingPayload.items,
          stage: 'ready',
          analysis: analysis,
          completedAt: completedAt
        }
      };

      this.reportService.update(readyPayload as any).subscribe();
    }
  });
}, processingDelay);
```

**Временная диаграмма:**

```
T=0: User clicks "Создать"
    ↓
    Создание pending отчета
    ↓
    Немедленный переход на /report/list
    ↓
    setTimeout запущен (3-6 сек)
    ↓
T=0-6: Пользователь видит отчет со статусом "Ожидание"
    ↓
T=3-6: setTimeout завершается
    ↓
    generateAnalysisForReport() вызывается
    ↓
    Получение mock/real анализа
    ↓
    Обновление отчета на status='ready'
    ↓
    BehaviorSubject.next() эмитит обновление
    ↓
    Все подписанные компоненты получают обновление
    ↓
    Если пользователь на странице detail:
        Автоматическое обновление UI
```

**Реактивность:**

```
DemoService.update()
    ↓
subject.next(новый список)
    ↓
Все активные подписчики:
    ListComponent.getAll()
    DetailComponent.getByUuid()
    ↓
subscribe callback вызывается
    ↓
Компонент обновляет локальные данные
    ↓
Angular Change Detection
    ↓
UI обновляется автоматически
```

## Поток 4: Обновление статуса отчета

### Реактивное обновление через BehaviorSubject

**Сценарий:**

1. Пользователь открывает detail страницу отчета (status='pending')
2. Wizard завершает генерацию (status='ready')
3. Detail страница автоматически обновляется

**Механизм:**

```typescript
// demo.service.ts
update(updated: Report): void {
  const list = [...this.subject.getValue()];
  const idx = list.findIndex(s => s.uuid === updated.uuid);
  if (idx >= 0) list[idx] = { ...updated };
  this.subject.next(list);  // <- Ключевой момент
}
```

**Поток обновления:**

```
Wizard вызывает update(readyPayload)
    ↓
DemoService.update()
    ↓
Обновление элемента в массиве
    ↓
subject.next(обновленный список)
    ↓
BehaviorSubject эмитит новое значение
    ↓
Все активные подписчики получают обновление:

DetailComponent:
    getByUuid().subscribe() срабатывает
    ↓
    Получает обновленный Report
    ↓
    this.item = updatedReport
    ↓
    Пересчитывает aiResultsData
    ↓
    Angular Change Detection
    ↓
    UI обновляется (статус меняется на "Готов")

ListComponent:
    getAll().subscribe() срабатывает
    ↓
    Получает обновленный список
    ↓
    this.originalData = updatedList
    ↓
    applySort()
    ↓
    UI обновляется (строка таблицы обновляется)
```

## Поток 5: Локальная персистентность (localStorage)

### Сохранение изменений

```typescript
// demo.service.ts
private saveOverrides(list: Report[]) {
  const map: Record<string, Report> = {};
  for (const s of list) map[s.uuid] = s;
  localStorage.setItem(this.storageKey, JSON.stringify(map));
}
```

**Когда вызывается:**

- После `create()`
- После `update()`
- После `delete()`

**Структура в localStorage:**

```json
{
  "laboratory-demo-overrides-v1": "{\"uuid-1\": {...}, \"uuid-2\": {...}}"
}
```

### Загрузка при старте

```typescript
// demo.service.ts
constructor() {
  const base: Report[] = (demo as ReportList).units ?? [];
  const merged = this.mergeOverrides(base);
  this.subject = new BehaviorSubject<Report[]>(merged);
}

private mergeOverrides(base: Report[]): Report[] {
  const overrides: Record<string, Report> = this.loadOverrides();
  return base.map(src => ({ ...src, ...(overrides[src.uuid] ?? {}) }));
}
```

**Поток при загрузке приложения:**

```
Приложение стартует
    ↓
DemoService конструктор
    ↓
Загрузка demo.json (статика)
    ↓
loadOverrides() из localStorage
    ↓
mergeOverrides():
    Для каждого элемента из demo.json:
        Проверка есть ли override
        Если есть - применение
    ↓
BehaviorSubject инициализирован
    ↓
Компоненты подписываются
    ↓
Получают merged данные
```

**Приоритет данных:**

```
demo.json (базовые данные)
    +
localStorage (пользовательские изменения)
    =
Итоговые данные
```

Пример:
```
demo.json: { uuid: "1", name: "Report", status: "pending" }
localStorage: { "1": { status: "ready" } }
Результат: { uuid: "1", name: "Report", status: "ready" }
```

## Поток 6: Обработка ошибок

### API Fallback

```typescript
// data.service.ts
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

**Диаграмма обработки ошибок:**

```
Компонент вызывает getAll()
    ↓
DataService проверяет shouldUseApi()
    ↓
API режим: apiService.getAll()
    ↓
HTTP запрос к backend
    ↓
┌─────────────┬──────────────┐
│  Success    │    Error     │
│  200 OK     │ 404/500/etc  │
└──────┬──────┴──────┬───────┘
       │             │
       ▼             ▼
  Observable     catchError
  завершается    в data.service
  успешно             ↓
       │         console.warn
       │              ↓
       │         demoService.getAll()
       │              ↓
       └──────────────┴─────→ Observable<Report[]>
                              к компоненту
```

**Преимущества:**

1. Приложение никогда не падает из-за недоступности API
2. Разработчики могут работать без backend
3. Пользователи видят демо данные вместо ошибки

## Диаграммы состояний отчета

### Lifecycle отчета

```
┌─────────┐
│ Создание│
└────┬────┘
     ▼
┌─────────┐
│ Pending │ ← Отчет создан, ожидает обработки
└────┬────┘
     │
     ▼ (через 3-6 сек)
┌────────────┐
│ Processing │ ← Генерация анализа начата
└─────┬──────┘
      │
   ┌──┴───┐
   │      │
   ▼      ▼
┌──────┐ ┌──────┐
│Ready │ │Failed│ ← Обработка завершена или ошибка
└──────┘ └──────┘
```

### State transitions

```typescript
// Возможные переходы:
null → pending       // create()
pending → processing // generateAnalysisForReport() начинается
processing → ready   // анализ успешно завершен
processing → failed  // ошибка генерации
ready → processing   // регенерация (опционально)
```

## Принципы обработки данных

1. **Unidirectional Data Flow:**
   Данные текут в одном направлении: Service → Component → Template

2. **Immutability:**
   Данные не мутируются, создаются копии

3. **Reactive Programming:**
   Observable для асинхронных операций

4. **Separation of Concerns:**
   - Services - логика данных
   - Components - логика UI
   - Templates - отображение

5. **Optimistic UI:**
   Немедленное обновление UI, синхронизация в фоне

6. **Graceful Degradation:**
   Fallback на demo данные при ошибках API

7. **Local-First:**
   localStorage для персистентности demo данных
