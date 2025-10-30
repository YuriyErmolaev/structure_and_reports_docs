# Документация: api.service.ts

## Расположение файла

```
src/app/pages/report/api.service.ts
```

## Назначение

`ReportApiService` - сервис для работы с RESTful HTTP API отчётов. Обеспечивает взаимодействие с backend сервером, выполняя CRUD операции и специализированные запросы для генерации анализа поведения.

## Размер и структура

- **Размер:** 87 строк
- **Тип:** Angular Service
- **Scope:** providedIn: 'root' (singleton)
- **Зависимости:** HttpClient, DataSourceService
- **Протокол:** REST API over HTTP

## Архитектурная роль

Этот сервис реализует паттерн **Repository** для доступа к удалённым данным через HTTP. Основные обязанности:

1. **HTTP взаимодействие** - GET, POST, PUT, DELETE запросы
2. **Типизация** - строгая типизация запросов и ответов через generics
3. **URL management** - построение корректных URL для API endpoints
4. **Error handling** - обработка HTTP ошибок и их логирование

## Полный код с объяснениями

### Импорты и декларации

```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable, of } from 'rxjs';
import { map, catchError } from 'rxjs/operators';
import { Report } from '../../models/report.model';
import { DataSourceService } from '../../services/data-source.service';
```

**Объяснение:**
- `Injectable` - декоратор для DI системы Angular
- `HttpClient` - Angular HTTP клиент для выполнения запросов
- `Observable, of` - RxJS примитивы для асинхронных операций
- `map, catchError` - операторы для трансформации данных и обработки ошибок
- `Report` - модель данных отчёта
- `DataSourceService` - предоставляет конфигурацию API (базовый URL)

### Декоратор и конструктор

```typescript
@Injectable({ providedIn: 'root' })
export class ReportApiService {
  constructor(
    private http: HttpClient,
    private dataSource: DataSourceService
  ) {}
```

**Объяснение:**
- `providedIn: 'root'` - создаёт singleton на уровне приложения
- `HttpClient` - Angular сервис для HTTP запросов (из @angular/common/http)
- `DataSourceService` - нужен для получения базового URL API

### Метод getApiUrl() - Построение URL для API endpoints

```typescript
private getApiUrl(path: string): string {
  return `${this.dataSource.getApiRoot()}${path}`;
}
```

**Логика:**
- **private** - метод используется только внутри сервиса
- Объединяет базовый URL (например, `http://localhost:3000`) с путём (например, `/reports`)
- Результат: `http://localhost:3000/reports`
- Централизованное управление базовым URL через `DataSourceService`

**Преимущества:**
- Легко изменить базовый URL в одном месте
- Нет дублирования URL в коде
- Поддержка различных окружений (dev, staging, production)

### Метод getAll() - Получение списка всех отчётов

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

**HTTP запрос:**
```
GET /reports
```

**Объяснение:**
- `http.get<Report[]>()` - generic тип указывает ожидаемую структуру ответа
- `this.getApiUrl('/reports')` - строит полный URL
- `pipe(catchError())` - перехватывает ошибки HTTP запроса
- `throw err` - пробрасывает ошибку дальше (для обработки в DataService)
- Возвращает `Observable<Report[]>` - поток данных

**Типичный ответ сервера:**
```json
[
  {
    "uuid": "rpt-xxx",
    "id": "RPT-001",
    "name": "Отчёт 1",
    "items": { ... },
    "meta": { ... }
  },
  ...
]
```

### Метод getById() - Получение отчёта по внутреннему ID

```typescript
getById(id: string): Observable<Report | undefined> {
  return this.http.get<Report>(this.getApiUrl(`/reports/by-id/${id}`)).pipe(
    map(report => report || undefined),
    catchError(err => {
      console.error('[ReportApiService] getById failed:', err);
      return of(undefined);
    })
  );
}
```

**HTTP запрос:**
```
GET /reports/by-id/RPT-001
```

**Объяснение:**
- Использует специальный endpoint `/reports/by-id/{id}`
- `map(report => report || undefined)` - гарантирует возврат undefined если отчёт не найден
- `catchError(() => of(undefined))` - при ошибке возвращает undefined вместо пробрасывания
- **Отличие от других методов:** не пробрасывает ошибку, а возвращает undefined

**Почему не пробрасывается ошибка?**
- 404 (Not Found) - это нормальная ситуация, а не исключительная
- Компоненту проще работать с `undefined`, чем обрабатывать ошибку

### Метод getByUuid() - Получение отчёта по UUID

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

**HTTP запрос:**
```
GET /reports/rpt-xxxx-xxxx-xxxx
```

**Объяснение:**
- Основной способ получения отчёта (UUID используется в URL)
- REST-like endpoint: `/reports/{uuid}`
- Аналогичная логика обработки ошибок как в `getById()`

**Разница между id и uuid:**
- `id` - внутренний идентификатор (RPT-001), читаемый
- `uuid` - глобально уникальный идентификатор (rpt-xxxx-xxxx), для REST API

### Метод create() - Создание нового отчёта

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

**HTTP запрос:**
```
POST /reports
Content-Type: application/json

{
  "name": "Новый отчёт",
  "items": {
    "reportType": "single",
    "interviewUuids": ["uuid-1"],
    "stage": "pending"
  }
}
```

**Объяснение:**
- `http.post<Report>()` - отправляет POST запрос с телом
- `Partial<Report>` - не все поля обязательны (сервер сгенерирует uuid, id, meta)
- Возвращает созданный объект с сгенерированными полями
- Ошибка пробрасывается (для обработки в DataService)

**Типичный ответ сервера (201 Created):**
```json
{
  "uuid": "rpt-xxxx-generated",
  "id": "RPT-123",
  "name": "Новый отчёт",
  "status": "pending",
  "items": { ... },
  "meta": {
    "createdAt": "2025-10-30T10:00:00Z",
    "createdBy": "user-uuid"
  }
}
```

### Метод update() - Обновление существующего отчёта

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

**HTTP запрос:**
```
PUT /reports/rpt-xxxx-xxxx
Content-Type: application/json

{
  "uuid": "rpt-xxxx-xxxx",
  "id": "RPT-001",
  "name": "Обновлённое название",
  "items": { ... },
  "meta": { ... }
}
```

**Объяснение:**
- `http.put<Report>()` - отправляет PUT запрос (полная замена ресурса)
- UUID берётся из объекта `updated.uuid`
- Отправляется полный объект (REST идиоматика для PUT)
- Возвращает обновлённый объект

**REST семантика PUT:**
- Идемпотентная операция (повторный вызов даёт тот же результат)
- Полная замена ресурса (не частичное обновление)
- Если ресурса нет - может создать новый (зависит от backend)

### Метод delete() - Удаление отчёта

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

**HTTP запрос:**
```
DELETE /reports/rpt-xxxx-xxxx
```

**Объяснение:**
- `http.delete<void>()` - не возвращает данных, только статус
- Удаление по UUID
- Возвращает `Observable<void>` - пустой поток для сигнала завершения
- Ошибка пробрасывается

**Типичные ответы сервера:**
- `204 No Content` - успешное удаление без тела ответа
- `404 Not Found` - отчёт не найден
- `403 Forbidden` - нет прав на удаление

### Метод generateAnalysisForReport() - Генерация анализа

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

**HTTP запрос:**
```
POST /reports/analyze
Content-Type: application/json

{
  "interviewUuids": ["uuid-1", "uuid-2", "uuid-3"],
  "patterns": {
    "affiliative": {
      "mimicFeatures": {
        "emotions": ["happiness", "surprise"],
        "actionUnits": ["AU06", "AU12"]
      }
    },
    "agonistic": {
      "mimicFeatures": {
        "emotions": ["anger", "fear", "disgust"],
        "actionUnits": ["AU04", "AU07", "AU23"]
      }
    }
  }
}
```

**Объяснение:**
- Специфичный endpoint для вычислительно-тяжёлой операции
- `interviewUuids` - список интервью для анализа
- `patterns` - опциональные паттерны для детекции поведения
- Возвращает `Observable<any>` - структура зависит от типа анализа
- Backend выполняет анализ видео, детекцию эмоций, подсчёт паттернов

**Типичный ответ (упрощённо):**
```json
{
  "aiResults": {
    "affiliativeBehavior": {
      "count": 15,
      "totalDuration": 45.2,
      "averageDuration": 3.01
    },
    "agonisticBehavior": { ... }
  },
  "humanResults": { ... },
  "comparison": {
    "accuracy": 91.5,
    "falsePositives": 2
  }
}
```

## Ключевые паттерны и принципы

### 1. Repository Pattern

Инкапсулирует логику доступа к данным через HTTP:

```typescript
// Компонент не знает о HTTP деталях:
this.apiService.getAll().subscribe(reports => { ... });
```

### 2. Generic Types для типобезопасности

```typescript
http.get<Report[]>(url)  // TypeScript знает тип ответа
http.post<Report>(url, data)
http.delete<void>(url)
```

### 3. RxJS Operators для обработки данных

```typescript
.pipe(
  map(report => report || undefined),  // Трансформация
  catchError(err => of(undefined))      // Обработка ошибок
)
```

### 4. REST API Convention

```
GET    /reports          - список
GET    /reports/{uuid}   - один по UUID
GET    /reports/by-id/{id} - один по ID
POST   /reports          - создание
PUT    /reports/{uuid}   - обновление
DELETE /reports/{uuid}   - удаление
POST   /reports/analyze  - кастомная операция
```

### 5. Error Handling

Два подхода в зависимости от семантики:

**Пробрасывание ошибки** (для критичных операций):
```typescript
catchError(err => {
  console.error('Operation failed:', err);
  throw err; // Обработает вышестоящий слой
})
```

**Возврат значения по умолчанию** (для поиска):
```typescript
catchError(err => {
  console.error('Not found:', err);
  return of(undefined); // Не найдено - не ошибка
})
```

## HTTP перехватчики (Interceptors)

Этот сервис использует стандартные Angular HTTP interceptors (если настроены):

1. **Auth Interceptor** - добавляет токены авторизации
2. **Error Interceptor** - глобальная обработка ошибок
3. **Logging Interceptor** - логирование всех запросов

Пример настройки в `app.config.ts`:
```typescript
provideHttpClient(
  withInterceptors([authInterceptor, errorInterceptor])
)
```

## Работа с CORS

При разработке frontend и backend на разных портах нужна настройка CORS:

**Backend (Node.js/Express):**
```javascript
app.use(cors({
  origin: 'http://localhost:4200', // Angular dev server
  credentials: true
}));
```

**Angular Proxy (angular.json):**
```json
{
  "/api": {
    "target": "http://localhost:3000",
    "secure": false,
    "changeOrigin": true
  }
}
```

## Использование в компонентах

### Прямое использование (не рекомендуется)

```typescript
// Компонент напрямую вызывает API сервис:
this.apiService.getAll().subscribe(reports => {
  // Что делать если API недоступен?
});
```

### Через Data Service (рекомендуется)

```typescript
// Компонент использует Facade с fallback:
this.dataService.getAll().subscribe(reports => {
  // Данные придут в любом случае (API или Demo)
});
```

## Связь с другими сервисами

```
Component
   ↓
ReportDataService (facade)
   ↓
ReportApiService ← DataSourceService (config)
   ↓                     ↓
HttpClient           getApiRoot()
   ↓
HTTP Interceptors
   ↓
Backend API
```

## Тестирование

### Unit тесты с HttpTestingController

```typescript
import { HttpTestingController } from '@angular/common/http/testing';

it('should fetch all reports', () => {
  const mockReports: Report[] = [/* ... */];

  apiService.getAll().subscribe(reports => {
    expect(reports).toEqual(mockReports);
  });

  const req = httpMock.expectOne('/api/reports');
  expect(req.request.method).toBe('GET');
  req.flush(mockReports);
});
```

### Integration тесты

```typescript
it('should handle 404 gracefully', () => {
  apiService.getByUuid('non-existent').subscribe(result => {
    expect(result).toBeUndefined();
  });

  const req = httpMock.expectOne('/api/reports/non-existent');
  req.flush(null, { status: 404, statusText: 'Not Found' });
});
```

## Обработка различных HTTP статусов

```typescript
// 200 OK - успех
// 201 Created - создан новый ресурс
// 204 No Content - успех без тела ответа
// 400 Bad Request - ошибка валидации
// 401 Unauthorized - не авторизован
// 403 Forbidden - нет прав
// 404 Not Found - ресурс не найден
// 500 Internal Server Error - ошибка сервера
```

## Заключение

`ReportApiService` - это типобезопасный HTTP клиент для работы с REST API отчётов. Он следует лучшим практикам Angular и TypeScript, обеспечивая:

- Строгую типизацию запросов и ответов
- Централизованное управление URL
- Корректную обработку ошибок
- REST-like API design
- Лёгкое тестирование через HttpTestingController

В связке с `ReportDataService` (фасад) и `ReportDemoService` (fallback) создаёт надёжную архитектуру доступа к данным.
