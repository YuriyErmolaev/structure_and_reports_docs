# Документация: detail.component.ts

## Расположение

```
src/app/pages/report/detail/detail.component.ts
```

## Назначение

Компонент детального просмотра отчёта - отображает полную информацию об отчёте включая результаты анализа нейросетью, верификацию профайлером, сравнительную таблицу, эмоциональную статистику и Action Units (FACS).

## Размер: 240 строк

## Ключевые интерфейсы

```typescript
interface BehaviorRow {
  name: string;           // 'Аффилиативное поведение' / 'Агонистическое поведение'
  count: number;          // Количество реакций
  totalDuration: number;  // Общая длительность (секунды)
  averageDuration: number; // Средняя продолжительность
}

interface ComparisonRow {
  metric: string;  // Название метрики
  value: number;   // Числовое значение
}

interface TransitionRow {
  from: number;          // Кадр начала
  to: number;            // Кадр конца
  fromEmotion: string;   // Исходная эмоция
  toEmotion: string;     // Целевая эмоция
}
```

## Основные свойства компонента

```typescript
uuid = '';                    // UUID отчёта из URL
item: Report | null = null;   // Загруженный отчёт
loading = true;               // Индикатор загрузки
notFound = false;             // Отчёт не найден

// Данные для таблиц
aiResultsData: BehaviorRow[] = [];
humanResultsData: BehaviorRow[] = [];
comparisonData: ComparisonRow[] = [];
transitionData: TransitionRow[] = [];
```

## Ключевая логика

### ngOnInit - Загрузка и обработка данных

```typescript
ngOnInit(): void {
  // 1. Получаем UUID из URL параметров
  this.uuid = this.route.snapshot.paramMap.get('uuid') || '';

  // 2. Подписываемся на данные отчёта (реактивное обновление)
  this.dataService.getByUuid(this.uuid).subscribe(report => {
    this.item = report || null;
    this.notFound = !this.item;
    this.loading = false;

    if (this.item) {
      // 3. Трансформируем данные для таблиц
      this.transformAiResults(this.item);
      this.transformHumanResults(this.item);
      this.transformComparison(this.item);
      this.transformTransitions(this.item);
    }
  });
}
```

**Почему не отписываемся?**
- Demo режим: BehaviorSubject продолжает эмитить обновления
- При изменении статуса отчёта (pending → processing → ready) компонент автоматически обновляется

### Трансформация данных для отображения

**AI результаты:**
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

**Comparison метрики:**
```typescript
const comp = this.item.items.analysis?.comparison;
if (comp) {
  this.comparisonData = [
    { metric: 'Ложные определения нейросетью', value: comp.falsePositivesAI },
    { metric: 'Ложные определения профайлером', value: comp.falsePositivesHuman },
    { metric: 'Истинные не обнаруженные сетью', value: comp.truePositivesAIMissed },
    { metric: 'Истинные не обнаруженные профайлером', value: comp.truePositivesHumanMissed }
  ];
}
```

### downloadJson - Экспорт данных

```typescript
downloadJson(): void {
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

**Объяснение:**
1. Сериализация объекта в JSON (с форматированием)
2. Создание Blob с MIME типом
3. Создание временного URL
4. Программный клик для скачивания
5. Очистка URL из памяти

### Утилиты локализации

```typescript
getStatusLabel(status: string): string {
  const labels: Record<string, string> = {
    'pending': 'Ожидание', 'processing': 'Обработка',
    'ready': 'Готов', 'failed': 'Ошибка'
  };
  return labels[status] || status;
}

getEmotionLabel(emotion: string): string {
  const labels: Record<string, string> = {
    'anger': 'Гнев', 'disgust': 'Отвращение',
    'fear': 'Страх', 'happiness': 'Счастье',
    'sadness': 'Грусть', 'surprise': 'Удивление',
    'neutral': 'Нейтральность'
  };
  return labels[emotion] || emotion;
}
```

### countEnabledPatterns - Подсчёт выбранных паттернов

```typescript
countEnabledPatterns(complex: any): number {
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

## Отображаемые секции

1. **Основная информация** - ID, UUID, тип, статус, даты
2. **Описание** - текстовое описание отчёта
3. **Список интервью** - UUID привязанных интервью
4. **Статус блок** - для pending/processing отчётов
5. **Результаты нейросети** - таблица аффилиативного/агонистического поведения
6. **Результаты профайлера** - верификация человеком
7. **Сравнение** - метрики точности и ошибок
8. **Сводка по эмоциям** - статистика (mean, median, max, peaks)
9. **Переходы между эмоциями** - таблица transitions
10. **Action Units** - FACS данные (первые 5 кадров)
11. **Экспорт** - скачать JSON

## Ключевые паттерны

**Реактивное обновление:**
```typescript
// Подписка живёт всё время жизни компонента
this.dataService.getByUuid(this.uuid).subscribe(report => {
  // Автоматически обновляется при изменении данных
});
```

**Условный рендеринг:**
```html
<div *ngIf="loading">Загрузка...</div>
<div *ngIf="!loading && notFound">Отчет не найден</div>
<div *ngIf="!loading && item as r">
  <!-- Основной контент -->
</div>
```

**Трансформация данных:**
- Сырые данные из Report → BehaviorRow[] для таблиц
- Обеспечивает separation of concerns (данные vs представление)

## Связь с другими компонентами

```
DetailComponent
   ↓
ReportDataService.getByUuid(uuid)
   ↓
Observable<Report | undefined>
   ↓
Трансформация в row data
   ↓
Material Tables рендерят
```

## Заключение

DetailComponent - комплексный компонент просмотра с:
- Реактивным обновлением данных
- Множественными представлениями (таблицы, expansion panels)
- Трансформацией данных для UI
- Экспортом в JSON
- Поддержкой различных статусов отчёта

Центральный компонент для анализа результатов системы детекции поведения.
