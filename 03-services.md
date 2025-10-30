# Документация по сервисам отчетов

## Обзор

Сервисы обеспечивают доступ к данным отчетов через три уровня абстракции:

1. **ReportDataService** - фасад, выбирает API или Demo режим
2. **ReportApiService** - работа с реальным backend API
3. **ReportDemoService** - работа с локальными demo данными

Файлы находятся в `/src/app/pages/report/`:
- `data.service.ts`
- `api.service.ts`
- `demo.service.ts`

## Архитектура трехуровневой системы

```
Component (list/detail/wizard)
         ↓
   DataService (фасад)
      ↓         ↓
 ApiService  DemoService
      ↓         ↓
  Backend    localStorage
```

**Преимущества:**

1. Компоненты не знают об источнике данных
2. Легкое переключение между API и Demo
3. Автоматический fallback при ошибках API
4. Единообразный интерфейс

## ReportDataService - фасад

Файл: `/src/app/pages/report/data.service.ts`

### Декларация сервиса

```typescript
@Injectable({ providedIn: 'root' })
export class ReportDataService {
  constructor(
    private dataSource: DataSourceService,
    private demoService: ReportDemoService,
    private apiService: ReportApiService
  ) {}
}
```

**Синтаксис @Injectable:**

- `@Injectable` - Angular декоратор, делает класс инъектируемым
- `{ providedIn: 'root' }` - singleton на уровне приложения
- Создается один экземпляр для всего приложения

**Dependency Injection:**

```typescript
constructor(
  private dataSource: DataSourceService,
  private demoService: ReportDemoService,
  private apiService: ReportApiService
) {}
```

Angular автоматически создает и передает зависимости:
- `private` - создает поле класса и инициализирует его
- Эквивалентно:
  ```typescript
  private dataSource: DataSourceService;
  constructor(dataSource: DataSourceService) {
    this.dataSource = dataSource;
  }
  ```

### Метод getAll()

```typescript
getAll(): Observable<Report[]> {
  if (this.dataSource.shouldUseApi()) {
    console.log('[ReportDataService] Using API mode');
    return this.apiService.getAll().pipe(
      catchError(err => {
        console.warn('[ReportDataService] API failed, fallback to demo:', err);
        return this.demoService.getAll();
      })
    );
  }
  console.log('[ReportDataService] Using DEMO mode');
  return this.demoService.getAll();
}
```

**Логика:**

1. **Проверка режима:**
   ```typescript
   if (this.dataSource.shouldUseApi())
   ```
   DataSourceService определяет режим (API/Demo) через конфигурацию.

2. **API режим с fallback:**
   ```typescript
   return this.apiService.getAll().pipe(
     catchError(err => {
       console.warn('[ReportDataService] API failed, fallback to demo:', err);
       return this.demoService.getAll();
     })
   );
   ```

   **Синтаксис RxJS:**
   - `pipe()` - метод Observable для применения операторов
   - `catchError` - RxJS оператор для обработки ошибок
   - Принимает функцию: `(err) => Observable`

   **Логика fallback:**
   - Если API запрос успешен → возвращает данные API
   - Если API запрос ошибся → автоматически переключается на Demo

3. **Demo режим:**
   ```typescript
   return this.demoService.getAll();
   ```
   Напрямую возвращает демо данные.

### Метод getByUuid()

```typescript
getByUuid(uuid: string): Observable<Report | undefined> {
  if (this.dataSource.shouldUseApi()) {
    return this.apiService.getByUuid(uuid).pipe(
      catchError(err => {
        console.warn('[ReportDataService] API failed, fallback to demo:', err);
        return this.demoService.getByUuid(uuid);
      })
    );
  }
  return this.demoService.getByUuid(uuid);
}
```

**Отличия от getAll:**

- Параметр: `uuid: string`
- Возвращает: `Observable<Report | undefined>` вместо `Observable<Report[]>`

**TypeScript union type:**

```typescript
Report | undefined
```

Значение может быть либо Report, либо undefined (если не найдено).

### Метод create()

```typescript
create(report: Partial<Report>): Observable<Report> {
  if (this.dataSource.shouldUseApi()) {
    return this.apiService.create(report).pipe(
      catchError(err => {
        console.warn('[ReportDataService] API failed, using demo:', err);
        const created = this.demoService.create(report);
        return of(created);
      })
    );
  }
  const created = this.demoService.create(report);
  return of(created);
}
```

**TypeScript Partial:**

```typescript
report: Partial<Report>
```

`Partial<T>` - утилитный тип TypeScript, делает все поля опциональными.

```typescript
// Report:
{ uuid: string; id: string; name: string; ... }

// Partial<Report>:
{ uuid?: string; id?: string; name?: string; ... }
```

Полезно для создания, когда не все поля заполнены заранее.

**RxJS of():**

```typescript
return of(created);
```

`of()` - RxJS функция, создает Observable из значения.

```typescript
const created = this.demoService.create(report); // Report
return of(created); // Observable<Report>
```

**Логика:**

- `demoService.create()` возвращает синхронное значение (Report)
- Оборачиваем в Observable для единообразия интерфейса

### Метод update()

```typescript
update(updated: Report): Observable<void> {
  if (this.dataSource.shouldUseApi()) {
    return this.apiService.update(updated).pipe(
      switchMap(() => of(undefined)),
      catchError(err => {
        console.warn('[ReportDataService] API failed, using demo:', err);
        this.demoService.update(updated);
        return of(undefined);
      })
    );
  }
  this.demoService.update(updated);
  return of(undefined);
}
```

**RxJS switchMap:**

```typescript
switchMap(() => of(undefined))
```

`switchMap` - RxJS оператор, преобразует значение Observable.

**Логика:**
- `apiService.update()` возвращает `Observable<Report>`
- Но метод должен вернуть `Observable<void>`
- `switchMap(() => of(undefined))` отбрасывает результат

**Альтернативы:**

```typescript
// Вариант 1: map
this.apiService.update(updated).pipe(map(() => undefined))

// Вариант 2: switchMap
this.apiService.update(updated).pipe(switchMap(() => of(undefined)))

// Вариант 3: tap + mapTo (deprecated)
```

**TypeScript void:**

`Observable<void>` - Observable без значения, только сигнал завершения.

### Метод delete()

```typescript
delete(uuid: string): Observable<void> {
  if (this.dataSource.shouldUseApi()) {
    return this.apiService.delete(uuid).pipe(
      catchError(err => {
        console.warn('[ReportDataService] API failed, using demo:', err);
        this.demoService.delete(uuid);
        return of(undefined);
      })
    );
  }
  this.demoService.delete(uuid);
  return of(undefined);
}
```

**Логика:**

Аналогична update, но принимает только uuid.

### Метод generateAnalysisForReport()

```typescript
generateAnalysisForReport(interviewUuids: string[], patterns?: any): Observable<any> {
  if (this.dataSource.shouldUseApi()) {
    return this.apiService.generateAnalysisForReport(interviewUuids, patterns).pipe(
      catchError(err => {
        console.warn('[ReportDataService] API failed, fallback to demo:', err);
        return this.demoService.generateAnalysisForReport(interviewUuids, patterns);
      })
    );
  }
  return this.demoService.generateAnalysisForReport(interviewUuids, patterns);
}
```

**Опциональный параметр:**

```typescript
patterns?: any
```

`?` делает параметр опциональным. Можно вызвать:

```typescript
generateAnalysisForReport(['uuid1'])
generateAnalysisForReport(['uuid1'], {affiliative: {...}})
```

## ReportApiService - работа с backend

Файл: `/src/app/pages/report/api.service.ts`

### Декларация

```typescript
@Injectable({ providedIn: 'root' })
export class ReportApiService {
  constructor(
    private http: HttpClient,
    private dataSource: DataSourceService
  ) {}

  private getApiUrl(path: string): string {
    return `${this.dataSource.getApiRoot()}${path}`;
  }
}
```

**HttpClient:**

Angular сервис для HTTP запросов.

**getApiUrl():**

Формирует полный URL из базового пути и endpoint.

```typescript
// dataSource.getApiRoot() возвращает: "http://localhost:8000/api"
getApiUrl('/reports') // → "http://localhost:8000/api/reports"
```

**Template literals:**

```typescript
`${this.dataSource.getApiRoot()}${path}`
```

Синтаксис: обратные кавычки и `${expression}` для интерполяции.

### Метод getAll()

```typescript
getAll(): Observable<Report[]> {
  return this.http.get<Report[]>(this.getApiUrl('/reports')).pipe(
    catchError(err => {
      console.error('[ReportApiService] getAll failed:', err);
      throw err;
    })
  );
}
```

**HttpClient.get():**

```typescript
this.http.get<Report[]>(url)
```

Generic метод:
- `<Report[]>` - указывает тип возвращаемых данных
- TypeScript проверяет типы на этапе компиляции
- Возвращает: `Observable<Report[]>`

**Обработка ошибок:**

```typescript
catchError(err => {
  console.error('[ReportApiService] getAll failed:', err);
  throw err;
})
```

Логирует ошибку и пробрасывает дальше через `throw err`.

### Метод getByUuid()

```typescript
getByUuid(uuid: string): Observable<Report | undefined> {
  return this.http.get<Report>(this.getApiUrl(`/reports/${uuid}`)).pipe(
    map(report => report || undefined),
    catchError(err => {
      console.error('[ReportApiService] getByUuid failed:', err);
      return of(undefined);
    })
  );
}
```

**Template literal в URL:**

```typescript
this.getApiUrl(`/reports/${uuid}`)
// uuid = "abc123" → "/reports/abc123"
```

**RxJS map:**

```typescript
map(report => report || undefined)
```

Преобразует значение:
- Если `report` truthy (существует) → возвращает `report`
- Если `report` falsy (null/undefined) → возвращает `undefined`

**Логика обработки ошибок:**

```typescript
catchError(err => {
  console.error('[ReportApiService] getByUuid failed:', err);
  return of(undefined);
})
```

Вместо пробрасывания ошибки, возвращает `undefined` - сигнал "не найдено".

### Метод create()

```typescript
create(report: Partial<Report>): Observable<Report> {
  return this.http.post<Report>(this.getApiUrl('/reports'), report).pipe(
    catchError(err => {
      console.error('[ReportApiService] create failed:', err);
      throw err;
    })
  );
}
```

**HttpClient.post():**

```typescript
this.http.post<Report>(url, body)
```

- Первый аргумент - URL
- Второй аргумент - тело запроса (автоматически сериализуется в JSON)
- Generic `<Report>` - тип ответа

### Метод update()

```typescript
update(updated: Report): Observable<Report> {
  return this.http.put<Report>(this.getApiUrl(`/reports/${updated.uuid}`), updated).pipe(
    catchError(err => {
      console.error('[ReportApiService] update failed:', err);
      throw err;
    })
  );
}
```

**HttpClient.put():**

RESTful операция UPDATE - полная замена ресурса.

**URL с uuid:**

```typescript
`/reports/${updated.uuid}`
```

UUID берется из объекта updated.

### Метод delete()

```typescript
delete(uuid: string): Observable<void> {
  return this.http.delete<void>(this.getApiUrl(`/reports/${uuid}`)).pipe(
    catchError(err => {
      console.error('[ReportApiService] delete failed:', err);
      throw err;
    })
  );
}
```

**HttpClient.delete():**

RESTful операция DELETE.

**Generic <void>:**

DELETE обычно не возвращает тело ответа, только статус код.

### Метод generateAnalysisForReport()

```typescript
generateAnalysisForReport(interviewUuids: string[], patterns?: any): Observable<any> {
  return this.http.post<any>(this.getApiUrl('/reports/analyze'), {
    interviewUuids,
    patterns
  }).pipe(
    catchError(err => {
      console.error('[ReportApiService] generateAnalysisForReport failed:', err);
      throw err;
    })
  );
}
```

**Object shorthand:**

```typescript
{
  interviewUuids,
  patterns
}
```

ES6 синтаксис, эквивалентно:

```typescript
{
  interviewUuids: interviewUuids,
  patterns: patterns
}
```

## ReportDemoService - локальные данные

Файл: `/src/app/pages/report/demo.service.ts`

### Декларация и состояние

```typescript
@Injectable({ providedIn: 'root' })
export class ReportDemoService {
  private readonly storageKey = 'laboratory-demo-overrides-v1';
  private readonly base: Report[] = (demo as ReportList).units ?? [];
  private readonly subject = new BehaviorSubject<Report[]>(this.mergeOverrides(this.base));

  constructor() {}
}
```

**Импорт JSON:**

```typescript
import demo from './demo.json';
```

Импортирует JSON файл как объект JavaScript.

**Type assertion:**

```typescript
(demo as ReportList)
```

Говорит TypeScript интерпретировать `demo` как `ReportList`.

**Nullish coalescing:**

```typescript
(demo as ReportList).units ?? []
```

`??` оператор: если левое значение `null` или `undefined`, возвращает правое.

**BehaviorSubject:**

```typescript
private readonly subject = new BehaviorSubject<Report[]>(...)
```

RxJS тип Observable:
- Хранит текущее значение
- Новые подписчики сразу получают текущее значение
- `<Report[]>` - generic тип данных

**Инициализация:**

```typescript
new BehaviorSubject<Report[]>(this.mergeOverrides(this.base))
```

Вызывает метод `mergeOverrides()` для начального значения.

### Метод mergeOverrides()

```typescript
private mergeOverrides(base: Report[]): Report[] {
  const overrides: Record<string, Report> = this.loadOverrides();
  if (!overrides || Object.keys(overrides).length === 0) return base.map(x => ({ ...x }));
  return base.map(src => ({ ...src, ...(overrides[src.uuid] ?? {}) }));
}
```

**Record type:**

```typescript
Record<string, Report>
```

TypeScript утилитный тип: объект с ключами типа string и значениями типа Report.

Эквивалентно:

```typescript
{ [key: string]: Report }
```

**Проверка пустого объекта:**

```typescript
Object.keys(overrides).length === 0
```

`Object.keys()` возвращает массив ключей объекта.

**Spread operator для копирования:**

```typescript
base.map(x => ({ ...x }))
```

Создает новый массив с копиями объектов.

**Мержинг объектов:**

```typescript
return base.map(src => ({ ...src, ...(overrides[src.uuid] ?? {}) }));
```

Логика:
1. `{...src}` - копирует базовый объект
2. `overrides[src.uuid]` - ищет переопределения по uuid
3. `?? {}` - если нет переопределений, используется пустой объект
4. `...()` - spread применяет переопределения поверх базы

**Результат:**

Если в overrides есть `{uuid: "123", status: "ready"}`, а в base `{uuid: "123", status: "pending", name: "Report"}`, то результат:

```typescript
{uuid: "123", status: "ready", name: "Report"}
```

### Методы localStorage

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

**localStorage:**

Browser API для сохранения данных на клиенте:
- `setItem(key, value)` - сохранить (только строки)
- `getItem(key)` - получить

**JSON.stringify / JSON.parse:**

Преобразование между объектами JavaScript и строками JSON.

**Try-catch:**

```typescript
try {
  // может выбросить ошибку
} catch {
  return {};
}
```

Если JSON.parse не удался (некорректный JSON), возвращает пустой объект.

### Метод getAll()

```typescript
getAll(): Observable<Report[]> {
  return this.subject.asObservable();
}
```

**asObservable():**

Преобразует BehaviorSubject в Observable:
- Скрывает методы `.next()` от внешнего кода
- Предотвращает изменение состояния извне

### Метод getByUuid()

```typescript
getByUuid(uuid: string): Observable<Report | undefined> {
  return new Observable<Report | undefined>(subscriber => {
    const sub = this.subject.subscribe(list => {
      subscriber.next(list.find(s => s.uuid === uuid));
    });
    return () => sub.unsubscribe();
  });
}
```

**Создание Observable:**

```typescript
new Observable<Report | undefined>(subscriber => {
  // логика
  return () => {}; // cleanup
})
```

Конструктор принимает функцию с параметром `subscriber`.

**Подписка на subject:**

```typescript
const sub = this.subject.subscribe(list => {
  subscriber.next(list.find(s => s.uuid === uuid));
});
```

При каждом обновлении subject:
1. Получает актуальный список
2. Ищет элемент по uuid через `find()`
3. Отправляет результат через `subscriber.next()`

**Array.find():**

```typescript
list.find(s => s.uuid === uuid)
```

Возвращает первый элемент удовлетворяющий условию, или `undefined`.

**Cleanup функция:**

```typescript
return () => sub.unsubscribe();
```

Вызывается когда внешний код отписывается от Observable.

### Метод create()

```typescript
create(report: Partial<Report>): Report {
  const created: Report = {
    uuid: report.uuid || crypto.randomUUID(),
    id: report.id || `RPT-${Date.now()}`,
    name: report.name || 'New Report',
    type: 'report',
    subtype: report.subtype || 'single',
    status: report.status || 'pending',
    items: report.items || {
      reportType: 'single',
      interviewUuids: [],
      stage: 'pending',
      behaviorPatterns: {},
      createdAt: new Date().toISOString()
    }
  } as Report;

  const list = [...this.subject.getValue()];
  list.push(created);
  this.subject.next(list);
  this.saveOverrides(list);

  return created;
}
```

**Создание объекта с fallback значениями:**

```typescript
report.uuid || crypto.randomUUID()
```

Если `report.uuid` falsy (undefined/null/пустая строка), использует `crypto.randomUUID()`.

**crypto.randomUUID():**

Browser API для генерации UUID v4.

**Spread operator для копирования массива:**

```typescript
const list = [...this.subject.getValue()];
```

Создает новую копию массива из BehaviorSubject.

**Почему копия:**

```typescript
// Плохо:
const list = this.subject.getValue();
list.push(created); // мутирует оригинал

// Хорошо:
const list = [...this.subject.getValue()];
list.push(created); // мутирует копию
```

Immutability - не изменяем исходные данные.

**BehaviorSubject.next():**

```typescript
this.subject.next(list);
```

Публикует новое значение всем подписчикам.

### Метод update()

```typescript
update(updated: Report): void {
  const list = [...this.subject.getValue()];
  const idx = list.findIndex(s => s.uuid === updated.uuid);
  if (idx >= 0) list[idx] = { ...updated };
  else list.push({ ...updated });
  this.subject.next(list);
  this.saveOverrides(list);
}
```

**Array.findIndex():**

```typescript
const idx = list.findIndex(s => s.uuid === updated.uuid);
```

Возвращает индекс элемента или -1 если не найден.

**Логика update or insert:**

```typescript
if (idx >= 0) list[idx] = { ...updated };
else list.push({ ...updated });
```

- Если элемент найден (idx >= 0) - заменяет
- Если не найден (idx === -1) - добавляет в конец

**Spread для копирования:**

```typescript
list[idx] = { ...updated }
```

Создает копию объекта, избегая прямых ссылок.

### Метод delete()

```typescript
delete(uuid: string): void {
  let list = [...this.subject.getValue()];
  list = list.filter(s => s.uuid !== uuid);
  this.subject.next(list);
  this.saveOverrides(list);
}
```

**Array.filter():**

```typescript
list.filter(s => s.uuid !== uuid)
```

Создает новый массив, содержащий только элементы где `s.uuid !== uuid`.

Логика: удаляет элемент с указанным uuid.

### Метод generateAnalysisForReport()

```typescript
generateAnalysisForReport(interviewUuids: string[], patterns?: any): Observable<any> {
  return of({
    aiResults: {
      affiliativeBehavior: {
        reactionName: 'Affiliative',
        count: Math.floor(Math.random() * 10) + 5,
        totalDuration: Math.floor(Math.random() * 100) + 50,
        averageDuration: Math.floor(Math.random() * 10) + 5
      },
      agonisticBehavior: {
        reactionName: 'Agonistic',
        count: Math.floor(Math.random() * 8) + 2,
        totalDuration: Math.floor(Math.random() * 80) + 20,
        averageDuration: Math.floor(Math.random() * 8) + 3
      }
    },
    humanResults: { /* аналогично */ },
    comparison: {
      falsePositivesAI: Math.floor(Math.random() * 3),
      falsePositivesHuman: Math.floor(Math.random() * 3),
      truePositivesAIMissed: Math.floor(Math.random() * 2),
      truePositivesHumanMissed: Math.floor(Math.random() * 2),
      summary: 'Mock comparison results'
    }
  });
}
```

**Mock данные:**

Генерирует случайные данные для демо режима.

**Math.random() и Math.floor():**

```typescript
Math.floor(Math.random() * 10) + 5
```

- `Math.random()` - случайное число от 0 до 1
- `* 10` - от 0 до 10
- `Math.floor()` - округление вниз
- `+ 5` - сдвиг на 5

Результат: случайное целое от 5 до 14.

## Принципы работы

1. **Паттерн Фасад:**
   DataService скрывает сложность выбора источника данных

2. **Автоматический Fallback:**
   При ошибке API автоматически использует Demo

3. **Реактивность через RxJS:**
   Все методы возвращают Observable

4. **Immutability:**
   Данные не мутируются, создаются копии

5. **localStorage для персистентности:**
   Demo данные сохраняются между сеансами

6. **Единообразие интерфейса:**
   Api и Demo сервисы имеют одинаковые методы
