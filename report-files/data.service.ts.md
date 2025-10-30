# Документация: data.service.ts

## Расположение файла

```
src/app/pages/report/data.service.ts
```

## Назначение

`ReportDataService` - главный фасадный сервис для работы с отчётами. Предоставляет единый интерфейс доступа к данным отчётов, автоматически выбирая источник данных (API или Demo) и обеспечивая прозрачный fallback при ошибках API.

## Размер и структура

- **Размер:** 110 строк
- **Тип:** Angular Service
- **Scope:** providedIn: 'root' (singleton)
- **Зависимости:** DataSourceService, ReportDemoService, ReportApiService

## Архитектурная роль

Этот сервис реализует паттерн **Facade** (Фасад), скрывая сложность выбора источника данных и обработки ошибок. Основные обязанности:

1. **Выбор источника данных** - API или Demo режим
2. **Fallback механизм** - автоматический переход на Demo при ошибках API
3. **Единый интерфейс** - компоненты работают только с этим сервисом
4. **Логирование** - отслеживание режима работы и ошибок

## Полный код с объяснениями

### Импорты и декларации

```typescript
import { Injectable } from '@angular/core';
import { Observable, of } from 'rxjs';
import { catchError, switchMap } from 'rxjs/operators';
import { Report } from '../../models/report.model';
import { DataSourceService } from '../../services/data-source.service';
import { ReportDemoService } from './demo.service';
import { ReportApiService } from './api.service';
```

**Объяснение:**
- `Injectable` - декоратор для регистрации сервиса в DI системе Angular
- `Observable, of` - RxJS примитивы для реактивного программирования
- `catchError, switchMap` - RxJS операторы для обработки ошибок и трансформации потоков
- `Report` - TypeScript интерфейс модели отчёта
- `DataSourceService` - сервис управления конфигурацией источника данных
- `ReportDemoService, ReportApiService` - конкретные реализации доступа к данным

### Декоратор и конструктор

```typescript
@Injectable({ providedIn: 'root' })
export class ReportDataService {
  constructor(
    private dataSource: DataSourceService,
    private demoService: ReportDemoService,
    private apiService: ReportApiService
  ) {}
```

**Объяснение:**
- `@Injectable({ providedIn: 'root' })` - регистрирует сервис как singleton на уровне приложения
- Angular автоматически инжектит зависимости через конструктор
- `private` - создаёт свойства класса из параметров конструктора (синтаксический сахар TypeScript)

### Метод getAll() - Получение списка всех отчётов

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
1. Проверяет через `dataSource.shouldUseApi()` - какой режим активен
2. В **API режиме:**
   - Вызывает `apiService.getAll()`
   - При ошибке (через `catchError`) автоматически переключается на Demo
   - Пользователь не видит разницы - данные всё равно приходят
3. В **Demo режиме:**
   - Сразу вызывает `demoService.getAll()`

**Паттерн:** Graceful degradation - приложение продолжает работать даже при недоступности API

### Метод getById() - Получение отчёта по внутреннему ID

```typescript
getById(id: string): Observable<Report | undefined> {
  if (this.dataSource.shouldUseApi()) {
    return this.apiService.getById(id).pipe(
      catchError(err => {
        console.warn('[ReportDataService] API failed, fallback to demo:', err);
        return this.demoService.getById(id);
      })
    );
  }
  return this.demoService.getById(id);
}
```

**Объяснение:**
- Аналогичная логика fallback как в `getAll()`
- Возвращает `Report | undefined` - отчёт может не существовать
- `id` - это внутренний идентификатор типа "RPT-123", не UUID

### Метод getByUuid() - Получение отчёта по UUID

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

**Объяснение:**
- UUID используется для маршрутизации и внешних ссылок
- UUID глобально уникален, в отличие от id
- Важен для REST API и URL параметров

### Метод create() - Создание нового отчёта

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

**Объяснение:**
- Принимает `Partial<Report>` - не все поля обязательны при создании
- `demoService.create()` возвращает синхронный результат (Report)
- `of(created)` оборачивает синхронный результат в Observable для единообразия API
- В API режиме: POST запрос на сервер
- В Demo режиме: локальное создание и сохранение в localStorage

### Метод update() - Обновление существующего отчёта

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

**Объяснение:**
- Возвращает `Observable<void>` - операция не возвращает данных
- `switchMap(() => of(undefined))` - трансформирует результат API в void
- `demoService.update()` - синхронная операция, сразу сохраняет в localStorage
- В API режиме: PUT запрос на сервер

### Метод delete() - Удаление отчёта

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

**Объяснение:**
- Удаление по UUID (глобально уникальному идентификатору)
- Возвращает `Observable<void>` - только статус выполнения
- В API режиме: DELETE запрос на сервер
- В Demo режиме: удаление из localStorage

### Метод generateAnalysisForReport() - Генерация анализа для отчёта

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

**Объяснение:**
- Специфичный метод для генерации анализа поведения
- `interviewUuids` - список интервью для анализа
- `patterns` - опциональные паттерны поведения (аффилиативное/агонистическое)
- В API режиме: POST запрос с тяжёлыми вычислениями на бэкенде
- В Demo режиме: локальные вычисления на основе предзагруженных данных

## Ключевые паттерны и принципы

### 1. Facade Pattern (Фасад)

Скрывает сложность работы с двумя источниками данных за простым интерфейсом:

```typescript
// Компонент не знает откуда данные:
this.dataService.getAll().subscribe(reports => {
  // Данные могут быть из API или Demo
});
```

### 2. Graceful Degradation (Изящная деградация)

Приложение продолжает работать даже при отказе API:

```typescript
catchError(err => {
  console.warn('API failed, fallback to demo:', err);
  return this.demoService.getAll();
})
```

### 3. Dependency Injection

Angular автоматически предоставляет зависимости:

```typescript
constructor(
  private dataSource: DataSourceService,
  private demoService: ReportDemoService,
  private apiService: ReportApiService
) {}
```

### 4. Observable Pattern

Все методы возвращают Observable для единообразия и композиции:

```typescript
getAll(): Observable<Report[]>
getById(id: string): Observable<Report | undefined>
```

### 5. Error Handling

Каждый API вызов защищён обработчиком ошибок:

```typescript
.pipe(
  catchError(err => {
    console.warn('[ReportDataService] API failed:', err);
    return fallbackSource;
  })
)
```

## Использование в компонентах

### Пример подписки на данные

```typescript
// В компоненте:
export class ListComponent implements OnInit {
  constructor(private dataService: ReportDataService) {}

  ngOnInit() {
    this.dataService.getAll().subscribe({
      next: (reports) => {
        this.reports = reports;
      },
      error: (err) => {
        // Этот блок практически никогда не выполнится
        // благодаря fallback механизму
        console.error('Unexpected error:', err);
      }
    });
  }
}
```

### Пример создания отчёта

```typescript
createReport() {
  const newReport: Partial<Report> = {
    name: 'Новый отчёт',
    items: {
      reportType: 'single',
      interviewUuids: ['uuid-1', 'uuid-2'],
      stage: 'pending'
    }
  };

  this.dataService.create(newReport).subscribe(created => {
    console.log('Created report:', created);
  });
}
```

## Преимущества архитектуры

1. **Прозрачность** - компоненты не знают об источнике данных
2. **Надёжность** - автоматический fallback на Demo при ошибках
3. **Тестируемость** - легко мокировать DataSourceService
4. **Расширяемость** - легко добавить новые источники данных
5. **Единообразие** - все методы возвращают Observable

## Связь с другими сервисами

```
Component
   ↓
ReportDataService (facade) ← DataSourceService (config)
   ↓
   ├→ ReportApiService (HTTP) ← HttpClient
   └→ ReportDemoService (localStorage) ← BehaviorSubject
```

## Жизненный цикл

1. **Инициализация** - Angular создаёт singleton при старте приложения
2. **Конфигурация** - DataSourceService предоставляет настройки
3. **Запросы** - компоненты вызывают методы через Observable API
4. **Fallback** - при ошибках автоматически переключается на Demo
5. **Логирование** - все операции логируются в консоль

## Заключение

`ReportDataService` - это центральная точка доступа к данным отчётов, обеспечивающая гибкость, надёжность и простоту использования. Фасадный паттерн позволяет изолировать компоненты от деталей реализации источников данных, а механизм fallback гарантирует работоспособность приложения даже в условиях недоступности backend API.
