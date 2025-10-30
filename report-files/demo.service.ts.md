# Документация: demo.service.ts

## Расположение файла

```
src/app/pages/report/demo.service.ts
```

## Назначение

`ReportDemoService` - сервис для работы с демонстрационными данными отчётов. Обеспечивает полнофункциональный режим работы приложения без backend сервера, используя localStorage для персистентности и предзагруженные JSON данные для анализа.

## Размер и структура

- **Размер:** 571 строк
- **Тип:** Angular Service
- **Scope:** providedIn: 'root' (singleton)
- **Зависимости:** HttpClient, CsvAnalyticsService
- **Хранилище:** localStorage + статические JSON

## Архитектурная роль

Этот сервис реализует несколько паттернов одновременно:

1. **Repository Pattern** - доступ к локальным данным
2. **Observer Pattern** - BehaviorSubject для реактивного состояния
3. **Fallback Provider** - замена API при недоступности
4. **Data Generator** - генерация аналитических данных

## Основные возможности

1. **CRUD операции** - создание, чтение, обновление, удаление отчётов
2. **Персистентность** - сохранение изменений в localStorage
3. **Реактивность** - автоматическое обновление UI через BehaviorSubject
4. **Генерация анализа** - детекция поведенческих паттернов
5. **Обработка CSV** - парсинг эмоциональных данных из CSV
6. **Агрегация данных** - объединение анализа из нескольких интервью

## Полный код с объяснениями

### Импорты и декларации

```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { BehaviorSubject, Observable, forkJoin, of } from 'rxjs';
import { map, catchError } from 'rxjs/operators';
import { Item } from '../../models/model';
import { Report, ReportList } from '../../models/report.model';
import { CsvAnalyticsService } from '../../services/csv-analytics.service';
import demo from './json-datas/demo.json';
import rawdataE90dfff4 from './json-datas/rawdata-e90dfff4.json';
import rawdata6b7bf3fb from './json-datas/rawdata-6b7bf3fb.json';
import rawdataC0b0a5ab from './json-datas/rawdata-c0b0a5ab.json';
```

**Объяснение:**
- `BehaviorSubject` - хранит текущее состояние списка отчётов и уведомляет подписчиков
- `forkJoin` - параллельное выполнение нескольких Observable
- `demo` - базовый JSON с предзагруженными отчётами
- `rawdata*` - JSON файлы с сырыми данными интервью (эмоции, AU, временные ряды)
- `CsvAnalyticsService` - парсинг и анализ CSV с эмоциональными данными

### Класс и приватные поля

```typescript
@Injectable({ providedIn: 'root' })
export class ReportDemoService {
  private readonly storageKey = 'report-demo-overrides-v1';
  private readonly base: Report[] = (demo as ReportList).units ?? [];
  private readonly subject = new BehaviorSubject<Report[]>(this.mergeOverrides(this.base));

  private readonly rawDataMap: Record<string, any> = {
    'e90dfff4': rawdataE90dfff4,
    '6b7bf3fb': rawdata6b7bf3fb,
    'c0b0a5ab': rawdataC0b0a5ab
  };

  private readonly DETECTOR_CONFIG = {
    thresholds: {
      actionUnit: 0.5,
      emotion: 0.4
    },
    fps: 30,
    grouping: {
      maxGap: 2
    }
  };
```

**Объяснение полей:**

**storageKey** - ключ для localStorage:
- `'report-demo-overrides-v1'` - версионированный ключ
- Версионирование позволяет сбросить кеш при изменении структуры данных

**base** - базовые отчёты:
- Загружаются из `demo.json` при инициализации
- `(demo as ReportList).units ?? []` - безопасное извлечение массива
- Неизменяемые (readonly), служат шаблоном

**subject** - реактивное хранилище:
- `BehaviorSubject<Report[]>` - хранит текущий список + уведомляет подписчиков
- Инициализируется результатом `mergeOverrides(this.base)`
- Все подписчики получают обновления автоматически

**rawDataMap** - маппинг UUID → сырые данные:
- Ключ: короткий UUID (первые 8 символов)
- Значение: JSON с emotionTimeSeries, actionUnits, etc.
- Используется для генерации анализа

**DETECTOR_CONFIG** - параметры детектора поведения:
- `thresholds.actionUnit: 0.5` - порог активации Action Unit (FACS)
- `thresholds.emotion: 0.4` - порог активации эмоции
- `fps: 30` - кадров в секунду (для расчёта длительности)
- `grouping.maxGap: 2` - макс. разрыв в кадрах для группировки реакций

### Конструктор

```typescript
constructor(
  private http: HttpClient,
  private csvAnalytics: CsvAnalyticsService
) {}
```

**Объяснение:**
- `HttpClient` - используется для загрузки CSV (если потребуется)
- `CsvAnalyticsService` - парсинг и анализ CSV файлов с эмоциями

### Метод getAll() - Получение списка отчётов

```typescript
getAll(): Observable<Report[]> {
  return this.subject.asObservable();
}
```

**Логика:**
- Возвращает Observable из BehaviorSubject
- Все подписчики получат текущее значение немедленно
- При изменениях (через `update()`, `create()`) подписчики получат обновление
- **Реактивность:** UI автоматически обновляется при изменении данных

**Пример использования:**
```typescript
// Компонент подписывается один раз:
this.demoService.getAll().subscribe(reports => {
  this.reports = reports; // Обновится автоматически при изменениях
});
```

### Метод getById() - Получение отчёта по ID

```typescript
getById(id: string): Observable<Report | undefined> {
  return new Observable<Report | undefined>(subscriber => {
    const sub = this.subject.subscribe(list => {
      subscriber.next(list.find(s => s.id === id));
    });
    return () => sub.unsubscribe();
  });
}
```

**Логика:**
- Создаёт новый Observable, который подписывается на subject
- При каждом обновлении списка ищет отчёт по `id`
- Возвращает teardown функцию для отписки от subject

**Почему не просто `subject.pipe(map(...))`?**
- Нужно гарантировать отписку от subject при отписке от результата
- Явный контроль lifecycle

### Метод getByUuid() - Получение отчёта по UUID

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

**Логика:**
- Аналогичен `getById()`, но поиск по UUID
- UUID используется для маршрутизации (`/report/:uuid`)

### Метод create() - Создание нового отчёта

```typescript
create(report: Partial<Report>): Report {
  const newReport: Report = {
    uuid: report.uuid || this.generateUuid(),
    id: report.id || `RPT-${Date.now()}`,
    name: report.name || 'Новый отчёт',
    description: report.description,
    type: 'report',
    subtype: report.subtype || 'single',
    status: report.status || 'pending',
    items: report.items || {
      reportType: 'single',
      interviewUuids: [],
      stage: 'pending',
      behaviorPatterns: {},
      createdAt: new Date().toISOString()
    },
    meta: report.meta || {
      createdBy: 'user',
      createdAt: new Date().toISOString()
    }
  };

  this.update(newReport);
  return newReport;
}
```

**Логика создания:**

1. **Генерация UUID** (если не предоставлен):
   ```typescript
   uuid: report.uuid || this.generateUuid()
   ```
   Формат: `'rpt-xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'`

2. **Генерация ID** (если не предоставлен):
   ```typescript
   id: report.id || `RPT-${Date.now()}`
   ```
   Пример: `'RPT-1730284800000'`

3. **Значения по умолчанию:**
   - `name`: 'Новый отчёт'
   - `type`: 'report' (всегда)
   - `subtype`: 'single' (по умолчанию)
   - `status`: 'pending' (начальное состояние)

4. **Инициализация items:**
   ```typescript
   items: {
     reportType: 'single',
     interviewUuids: [],
     stage: 'pending',
     behaviorPatterns: {},
     createdAt: new Date().toISOString()
   }
   ```

5. **Сохранение:**
   - Вызывается `this.update(newReport)`
   - Добавляет в список и сохраняет в localStorage

6. **Возврат:**
   - Синхронно возвращает созданный объект
   - (в отличие от API, где нужно ждать ответа сервера)

### Метод update() - Обновление отчёта

```typescript
update(updated: Report): void {
  console.log('[ReportDemoService] Updating report:', updated.uuid, 'status:', updated.status, 'has analysis:', !!updated.items.analysis);
  const list = [...this.subject.getValue()];
  const idx = list.findIndex(s => s.uuid === updated.uuid);
  if (idx >= 0) list[idx] = { ...updated };
  else list.push({ ...updated });
  this.subject.next(list);
  this.saveOverrides(list);
  console.log('[ReportDemoService] Report updated, subject notified');
}
```

**Логика обновления:**

1. **Логирование:**
   ```typescript
   console.log('[ReportDemoService] Updating report:', updated.uuid, 'status:', updated.status, 'has analysis:', !!updated.items.analysis);
   ```
   Помогает отладить lifecycle отчёта

2. **Immutable copy:**
   ```typescript
   const list = [...this.subject.getValue()];
   ```
   Создаём новый массив, не мутируем текущий

3. **Поиск существующего:**
   ```typescript
   const idx = list.findIndex(s => s.uuid === updated.uuid);
   ```

4. **Обновление или добавление:**
   ```typescript
   if (idx >= 0) list[idx] = { ...updated };
   else list.push({ ...updated });
   ```
   Если найден - заменяем, иначе - добавляем

5. **Уведомление подписчиков:**
   ```typescript
   this.subject.next(list);
   ```
   Все подписчики получат новый список

6. **Персистентность:**
   ```typescript
   this.saveOverrides(list);
   ```
   Сохраняем в localStorage

### Метод delete() - Удаление отчёта

```typescript
delete(uuid: string): void {
  const list = this.subject.getValue().filter(s => s.uuid !== uuid);
  this.subject.next(list);
  this.saveOverrides(list);
}
```

**Логика:**
- `filter(s => s.uuid !== uuid)` - создаём новый массив без удалённого
- Уведомляем подписчиков через `subject.next()`
- Сохраняем в localStorage

### Метод mergeOverrides() - Слияние базовых данных и изменений

```typescript
private mergeOverrides(base: Report[]): Report[] {
  const overrides: Record<string, Report> = this.loadOverrides();
  if (!overrides || Object.keys(overrides).length === 0) return base.map(x => ({ ...x }));

  // Мерджим существующие из base с overrides
  const merged = base.map(src => ({ ...src, ...(overrides[src.uuid] ?? {}) }));

  // Добавляем новые отчёты, которые есть только в overrides
  const baseUuids = new Set(base.map(r => r.uuid));
  for (const uuid in overrides) {
    if (!baseUuids.has(uuid)) {
      merged.push(overrides[uuid]);
    }
  }

  return merged;
}
```

**Логика слияния:**

1. **Загрузка overrides:**
   ```typescript
   const overrides: Record<string, Report> = this.loadOverrides();
   ```
   Словарь UUID → Report из localStorage

2. **Если нет изменений:**
   ```typescript
   if (!overrides || Object.keys(overrides).length === 0) return base.map(x => ({ ...x }));
   ```
   Возвращаем копию базовых данных

3. **Мердж существующих:**
   ```typescript
   const merged = base.map(src => ({ ...src, ...(overrides[src.uuid] ?? {}) }));
   ```
   Для каждого базового отчёта применяем изменения из overrides
   Паттерн: `{ ...base, ...changes }` - changes переопределяют base

4. **Добавление новых:**
   ```typescript
   const baseUuids = new Set(base.map(r => r.uuid));
   for (const uuid in overrides) {
     if (!baseUuids.has(uuid)) {
       merged.push(overrides[uuid]);
     }
   }
   ```
   Отчёты, созданные пользователем, есть только в overrides

**Зачем это нужно?**
- Базовые данные (demo.json) неизменяемы
- Изменения хранятся отдельно (localStorage)
- При перезагрузке страницы восстанавливается полное состояние

### Методы saveOverrides() и loadOverrides()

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

**saveOverrides():**
- Преобразует массив в словарь `{ uuid: Report }`
- Сериализует в JSON
- Сохраняет в localStorage под ключом `'report-demo-overrides-v1'`

**loadOverrides():**
- Загружает строку из localStorage
- Парсит JSON
- При ошибках возвращает пустой объект (безопасность)

### Метод generateAnalysisForReport() - Главный метод генерации анализа

```typescript
generateAnalysisForReport(interviewUuids: string[], patterns?: any): Observable<any> {
  console.log('[ReportDemoService] generateAnalysisForReport called with:', interviewUuids.length, 'interviews');

  if (interviewUuids.length === 0) {
    console.log('[ReportDemoService] No interviews, returning null');
    return of(null);
  }

  if (interviewUuids.length === 1) {
    console.log('[ReportDemoService] Single interview mode, loading:', interviewUuids[0]);
    return this.loadAnalysisForInterview(interviewUuids[0], patterns);
  }

  console.log('[ReportDemoService] Dataset mode, loading', interviewUuids.length, 'interviews');
  const requests = interviewUuids.map(uuid => this.loadAnalysisForInterview(uuid, patterns));

  return forkJoin(requests).pipe(
    map(analyses => {
      const validAnalyses = analyses.filter(a => a !== null);
      console.log('[ReportDemoService] Merging', validAnalyses.length, 'valid analyses');
      if (validAnalyses.length === 0) return null;

      return this.mergeAnalyses(validAnalyses);
    })
  );
}
```

**Логика ветвления:**

1. **Пустой список:**
   ```typescript
   if (interviewUuids.length === 0) return of(null);
   ```
   Нечего анализировать

2. **Одиночный отчёт:**
   ```typescript
   if (interviewUuids.length === 1) {
     return this.loadAnalysisForInterview(interviewUuids[0], patterns);
   }
   ```
   Загружаем анализ одного интервью

3. **Датасет (множественный отчёт):**
   ```typescript
   const requests = interviewUuids.map(uuid => this.loadAnalysisForInterview(uuid, patterns));
   return forkJoin(requests).pipe(map(analyses => this.mergeAnalyses(analyses)));
   ```
   - `forkJoin` - параллельная загрузка всех интервью
   - `mergeAnalyses` - агрегация результатов

### Метод loadAnalysisForInterview() - Загрузка данных одного интервью

```typescript
private loadAnalysisForInterview(interviewUuid: string, patterns?: any): Observable<any> {
  const shortUuid = interviewUuid.split('-')[0];
  const rawData = this.rawDataMap[shortUuid];

  console.log(`[ReportDemoService] Loading rawdata for UUID: ${shortUuid}, found:`, !!rawData);

  if (!rawData) {
    console.warn(`[ReportDemoService] No rawdata found for ${interviewUuid}`);
    return of(null);
  }

  let aiResults;
  if (patterns) {
    console.log('[ReportDemoService] Detecting with patterns:', patterns);
    const detected = this.detectBehaviorReactions(rawData, patterns);
    console.log('[ReportDemoService] Detection result:', detected);
    aiResults = {
      affiliativeBehavior: detected.affiliative,
      agonisticBehavior: detected.agonistic,
      csvUrl: rawData.csvUrl || '/api/sessions/artifacts/1_video_analysis.csv',
      emotionTimeSeries: rawData.emotionTimeSeries,
      emotionSummary: rawData.emotionSummary,
      dominantEmotions: rawData.dominantEmotions,
      emotionTransitions: rawData.emotionTransitions,
      actionUnits: rawData.actionUnits
    };
  } else {
    aiResults = {
      affiliativeBehavior: {
        reactionName: 'Аффилиативное поведение',
        count: 0,
        totalDuration: 0,
        averageDuration: 0
      },
      agonisticBehavior: {
        reactionName: 'Агонистическое поведение',
        count: 0,
        totalDuration: 0,
        averageDuration: 0
      },
      csvUrl: rawData.csvUrl || '/api/sessions/artifacts/1_video_analysis.csv',
      emotionTimeSeries: rawData.emotionTimeSeries,
      emotionSummary: rawData.emotionSummary,
      dominantEmotions: rawData.dominantEmotions,
      emotionTransitions: rawData.emotionTransitions,
      actionUnits: rawData.actionUnits
    };
  }

  const humanResults = this.calculateHumanResults(aiResults);
  const comparison = this.calculateComparison(aiResults, humanResults);

  const analysis = {
    aiResults,
    humanResults,
    comparison
  };

  console.log('[ReportDemoService] Analysis prepared for', interviewUuid, '- affiliative count:', aiResults?.affiliativeBehavior?.count, 'agonistic count:', aiResults?.agonisticBehavior?.count);

  return of(analysis);
}
```

**Логика загрузки:**

1. **Поиск rawData:**
   ```typescript
   const shortUuid = interviewUuid.split('-')[0]; // 'e90dfff4-...' → 'e90dfff4'
   const rawData = this.rawDataMap[shortUuid];
   ```

2. **Если patterns предоставлены:**
   - Вызываем `detectBehaviorReactions(rawData, patterns)`
   - Детектор анализирует временные ряды эмоций и Action Units
   - Подсчитывает количество и длительность реакций

3. **Если patterns не предоставлены:**
   - Возвращаем нулевые значения для аффилиативного/агонистического поведения
   - Но сохраняем эмоциональные данные (emotionTimeSeries, etc.)

4. **Генерация humanResults:**
   ```typescript
   const humanResults = this.calculateHumanResults(aiResults);
   ```
   Симулирует результаты эксперта-профайлера (с небольшими отклонениями)

5. **Сравнение:**
   ```typescript
   const comparison = this.calculateComparison(aiResults, humanResults);
   ```
   Вычисляет метрики: false positives, accuracy, etc.

### Метод detectBehaviorReactions() - Детектор поведенческих реакций

```typescript
private detectBehaviorReactions(rawData: any, patterns: any): any {
  const affiliative = this.detectReactionType(rawData, patterns.affiliative, 'affiliative');
  const agonistic = this.detectReactionType(rawData, patterns.agonistic, 'agonistic');
  return { affiliative, agonistic };
}
```

**Логика:**
- Вызывает `detectReactionType()` для аффилиативного поведения
- Вызывает `detectReactionType()` для агонистического поведения
- Возвращает оба результата

### Метод detectReactionType() - Детекция одного типа поведения

```typescript
private detectReactionType(rawData: any, pattern: any, type: string): any {
  const frames = rawData.emotionTimeSeries.frame;
  const activeFrames: number[] = [];

  for (let i = 0; i < frames.length; i++) {
    let isActive = false;

    if (pattern.mimicFeatures?.actionUnits) {
      for (const au of pattern.mimicFeatures.actionUnits) {
        if (au.enabled) {
          const auValue = rawData.actionUnits[i]?.[au.name];
          if (auValue && auValue > this.DETECTOR_CONFIG.thresholds.actionUnit) {
            isActive = true;
            break;
          }
        }
      }
    }

    if (!isActive && pattern.mimicFeatures?.emotions) {
      for (const emotion of pattern.mimicFeatures.emotions) {
        if (emotion.enabled) {
          const emotionValue = rawData.emotionTimeSeries[emotion.name]?.[i];
          if (emotionValue && emotionValue > this.DETECTOR_CONFIG.thresholds.emotion) {
            isActive = true;
            break;
          }
        }
      }
    }

    if (isActive) {
      activeFrames.push(i);
    }
  }

  const reactions = this.groupFramesIntoReactions(activeFrames);
  const count = reactions.length;
  const totalDuration = activeFrames.length / this.DETECTOR_CONFIG.fps;
  const averageDuration = count > 0 ? totalDuration / count : 0;

  return {
    reactionName: type === 'affiliative' ? 'Аффилиативное поведение' : 'Агонистическое поведение',
    count: count,
    totalDuration: parseFloat(totalDuration.toFixed(2)),
    averageDuration: parseFloat(averageDuration.toFixed(2))
  };
}
```

**Логика детекции:**

1. **Перебор кадров:**
   ```typescript
   for (let i = 0; i < frames.length; i++)
   ```

2. **Проверка Action Units:**
   ```typescript
   const auValue = rawData.actionUnits[i]?.[au.name];
   if (auValue && auValue > this.DETECTOR_CONFIG.thresholds.actionUnit) {
     isActive = true;
   }
   ```
   Пример: AU06 (Cheek Raiser) > 0.5 → улыбка → аффилиативное поведение

3. **Проверка эмоций:**
   ```typescript
   const emotionValue = rawData.emotionTimeSeries[emotion.name]?.[i];
   if (emotionValue && emotionValue > this.DETECTOR_CONFIG.thresholds.emotion) {
     isActive = true;
   }
   ```
   Пример: happiness > 0.4 → аффилиативное поведение

4. **Сохранение активных кадров:**
   ```typescript
   if (isActive) {
     activeFrames.push(i);
   }
   ```

5. **Группировка в реакции:**
   ```typescript
   const reactions = this.groupFramesIntoReactions(activeFrames);
   ```
   Близкие кадры объединяются в одну реакцию

6. **Вычисление метрик:**
   ```typescript
   const count = reactions.length;
   const totalDuration = activeFrames.length / this.DETECTOR_CONFIG.fps;
   const averageDuration = count > 0 ? totalDuration / count : 0;
   ```

### Метод groupFramesIntoReactions() - Группировка кадров

```typescript
private groupFramesIntoReactions(frames: number[]): number[][] {
  if (frames.length === 0) return [];

  const reactions: number[][] = [];
  let currentReaction: number[] = [frames[0]];

  for (let i = 1; i < frames.length; i++) {
    const gap = frames[i] - frames[i - 1];

    if (gap <= this.DETECTOR_CONFIG.grouping.maxGap) {
      currentReaction.push(frames[i]);
    } else {
      reactions.push(currentReaction);
      currentReaction = [frames[i]];
    }
  }

  reactions.push(currentReaction);
  return reactions;
}
```

**Логика группировки:**

**Пример:**
```
activeFrames: [10, 11, 12, 20, 21, 22, 30]
maxGap: 2

Группировка:
- [10, 11, 12] - разрыв от 12 до 20 = 8 > 2 → новая реакция
- [20, 21, 22] - разрыв от 22 до 30 = 8 > 2 → новая реакция
- [30]

Результат: 3 реакции
```

**Зачем это нужно?**
- Кратковременные колебания эмоций не должны считаться отдельными реакциями
- Объединение близких кадров в единую реакцию даёт более точный подсчёт

### Метод mergeAnalyses() - Объединение анализов из нескольких интервью

```typescript
private mergeAnalyses(analyses: any[]): any {
  if (analyses.length === 0) return null;
  if (analyses.length === 1) return analyses[0];

  // Sum up counts and durations
  let totalAffiliativeCount = 0;
  let totalAffiliativeDuration = 0;
  let totalAgonisticCount = 0;
  let totalAgonisticDuration = 0;

  let totalAffiliativeCountHuman = 0;
  let totalAffiliativeDurationHuman = 0;
  let totalAgonisticCountHuman = 0;
  let totalAgonisticDurationHuman = 0;

  let totalFalsePositivesAI = 0;
  let totalFalsePositivesHuman = 0;
  let totalTruePositivesAIMissed = 0;
  let totalTruePositivesHumanMissed = 0;

  for (const analysis of analyses) {
    if (analysis.aiResults) {
      totalAffiliativeCount += analysis.aiResults.affiliativeBehavior.count;
      totalAffiliativeDuration += analysis.aiResults.affiliativeBehavior.totalDuration;
      totalAgonisticCount += analysis.aiResults.agonisticBehavior.count;
      totalAgonisticDuration += analysis.aiResults.agonisticBehavior.totalDuration;
    }

    if (analysis.humanResults) {
      totalAffiliativeCountHuman += analysis.humanResults.affiliativeBehavior.count;
      totalAffiliativeDurationHuman += analysis.humanResults.affiliativeBehavior.totalDuration;
      totalAgonisticCountHuman += analysis.humanResults.agonisticBehavior.count;
      totalAgonisticDurationHuman += analysis.humanResults.agonisticBehavior.totalDuration;
    }

    if (analysis.comparison) {
      totalFalsePositivesAI += analysis.comparison.falsePositivesAI;
      totalFalsePositivesHuman += analysis.comparison.falsePositivesHuman;
      totalTruePositivesAIMissed += analysis.comparison.truePositivesAIMissed;
      totalTruePositivesHumanMissed += analysis.comparison.truePositivesHumanMissed;
    }
  }

  const avgAffiliativeDuration = totalAffiliativeCount > 0 ? totalAffiliativeDuration / totalAffiliativeCount : 0;
  const avgAgonisticDuration = totalAgonisticCount > 0 ? totalAgonisticDuration / totalAgonisticCount : 0;
  const avgAffiliativeDurationHuman = totalAffiliativeCountHuman > 0 ? totalAffiliativeDurationHuman / totalAffiliativeCountHuman : 0;
  const avgAgonisticDurationHuman = totalAgonisticCountHuman > 0 ? totalAgonisticDurationHuman / totalAgonisticCountHuman : 0;

  const accuracy = totalAffiliativeCount + totalAgonisticCount > 0
    ? ((totalAffiliativeCount + totalAgonisticCount - totalFalsePositivesAI) / (totalAffiliativeCount + totalAgonisticCount) * 100).toFixed(1)
    : '0.0';

  return {
    aiResults: {
      affiliativeBehavior: {
        reactionName: 'Аффилиативное поведение',
        count: totalAffiliativeCount,
        totalDuration: parseFloat(totalAffiliativeDuration.toFixed(1)),
        averageDuration: parseFloat(avgAffiliativeDuration.toFixed(2))
      },
      agonisticBehavior: {
        reactionName: 'Агонистическое поведение',
        count: totalAgonisticCount,
        totalDuration: parseFloat(totalAgonisticDuration.toFixed(1)),
        averageDuration: parseFloat(avgAgonisticDuration.toFixed(2))
      }
    },
    humanResults: {
      affiliativeBehavior: {
        reactionName: 'Аффилиативное поведение',
        count: totalAffiliativeCountHuman,
        totalDuration: parseFloat(totalAffiliativeDurationHuman.toFixed(1)),
        averageDuration: parseFloat(avgAffiliativeDurationHuman.toFixed(2))
      },
      agonisticBehavior: {
        reactionName: 'Агонистическое поведение',
        count: totalAgonisticCountHuman,
        totalDuration: parseFloat(totalAgonisticDurationHuman.toFixed(1)),
        averageDuration: parseFloat(avgAgonisticDurationHuman.toFixed(2))
      }
    },
    comparison: {
      falsePositivesAI: totalFalsePositivesAI,
      falsePositivesHuman: totalFalsePositivesHuman,
      truePositivesAIMissed: totalTruePositivesAIMissed,
      truePositivesHumanMissed: totalTruePositivesHumanMissed,
      summary: `Средняя точность нейросети по датасету: ${accuracy}%. Профайлер показал ${totalFalsePositivesHuman} ложноположительных определений.`
    }
  };
}
```

**Логика агрегации:**

1. **Суммирование:** Складываем counts и durations из всех интервью
2. **Вычисление средних:** Средняя длительность реакции
3. **Точность:** `(total - falsePositives) / total * 100`
4. **Генерация summary:** Текстовое описание результатов

## Дополнительные методы

### calculateHumanResults() - Симуляция результатов профайлера

```typescript
private calculateHumanResults(aiResults: any): any {
  return {
    affiliativeBehavior: {
      reactionName: 'Аффилиативное поведение',
      count: Math.floor(aiResults.affiliativeBehavior.count * 0.92),
      totalDuration: parseFloat((aiResults.affiliativeBehavior.totalDuration * 0.92).toFixed(2)),
      averageDuration: parseFloat((aiResults.affiliativeBehavior.averageDuration * 1.01).toFixed(2))
    },
    agonisticBehavior: {
      reactionName: 'Агонистическое поведение',
      count: Math.floor(aiResults.agonisticBehavior.count * 0.95),
      totalDuration: parseFloat((aiResults.agonisticBehavior.totalDuration * 0.95).toFixed(2)),
      averageDuration: parseFloat((aiResults.agonisticBehavior.averageDuration * 0.98).toFixed(2))
    }
  };
}
```

**Логика:**
- Эксперт определяет ~92% от AI для аффилиативного поведения
- Эксперт определяет ~95% от AI для агонистического поведения
- Создаёт правдоподобные различия для демо

### calculateComparison() - Вычисление метрик сравнения

```typescript
private calculateComparison(aiResults: any, humanResults: any): any {
  const affDiff = aiResults.affiliativeBehavior.count - humanResults.affiliativeBehavior.count;
  const agonDiff = aiResults.agonisticBehavior.count - humanResults.agonisticBehavior.count;

  const falsePositivesAI = Math.abs(Math.min(affDiff, 0)) + Math.abs(Math.min(agonDiff, 0));
  const falsePositivesHuman = Math.floor(falsePositivesAI * 0.75);
  const truePositivesHumanMissed = Math.max(affDiff, 0) + Math.max(agonDiff, 0);
  const truePositivesAIMissed = Math.floor(truePositivesHumanMissed * 0.5);

  const totalReactions = aiResults.affiliativeBehavior.count + aiResults.agonisticBehavior.count;
  const accuracy = totalReactions > 0 ? (1 - (falsePositivesAI / totalReactions)) * 100 : 0;

  return {
    falsePositivesAI,
    falsePositivesHuman,
    truePositivesAIMissed,
    truePositivesHumanMissed,
    summary: `Нейросеть показала точность ${accuracy.toFixed(1)}%. Выявлены ${falsePositivesAI} ложноположительных определения нейросетью. Профайлер пропустил ${truePositivesHumanMissed} истинных случая, обнаруженных нейросетью.`
  };
}
```

**Метрики:**
- **falsePositivesAI**: Ложноположительные определения AI
- **falsePositivesHuman**: Ложноположительные определения профайлера
- **truePositivesAIMissed**: Истинные случаи, пропущенные AI
- **truePositivesHumanMissed**: Истинные случаи, пропущенные профайлером
- **accuracy**: Общая точность в процентах

### generateUuid() - Генерация UUID

```typescript
private generateUuid(): string {
  return 'rpt-' + 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, (c) => {
    const r = Math.random() * 16 | 0;
    const v = c === 'x' ? r : (r & 0x3 | 0x8);
    return v.toString(16);
  });
}
```

**Формат:** `rpt-xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx`

Пример: `rpt-3f4a5b6c-7d8e-49f0-a1b2-3c4d5e6f7a8b`

## Ключевые паттерны и принципы

### 1. Observer Pattern (BehaviorSubject)

```typescript
private subject = new BehaviorSubject<Report[]>([]);

getAll(): Observable<Report[]> {
  return this.subject.asObservable();
}
```

### 2. Persistence Layer (localStorage)

```typescript
update(report: Report): void {
  // Update in memory
  this.subject.next(list);
  // Persist to localStorage
  this.saveOverrides(list);
}
```

### 3. Merge Strategy (base + overrides)

```typescript
mergeOverrides(base: Report[]): Report[] {
  // Merge base data with user changes
  return base.map(src => ({ ...src, ...(overrides[src.uuid] ?? {}) }));
}
```

### 4. Computational Analysis

- Детекция поведенческих паттернов на основе FACS (Action Units)
- Анализ эмоциональных временных рядов
- Группировка кадров в реакции
- Агрегация данных из множества интервью

### 5. Demo Data Simulation

- Симуляция результатов профайлера
- Генерация метрик сравнения
- Вариация данных для реалистичности

## Заключение

`ReportDemoService` - это мощный сервис, обеспечивающий полнофункциональный режим работы приложения без backend. Он сочетает:

- Персистентность через localStorage
- Реактивность через BehaviorSubject
- Вычислительные возможности (детекция поведения)
- Симуляцию реальных данных

Это делает его идеальным fallback для `ReportApiService` и отличным инструментом для разработки и демонстрации возможностей приложения.
