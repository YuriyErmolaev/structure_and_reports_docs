# Документация: detail.component.html

## Расположение

```
src/app/pages/report/detail/detail.component.html
```

## Назначение

HTML шаблон для детального просмотра отчёта - отображает полную информацию включая результаты анализа, таблицы данных, эмоциональную статистику и Action Units.

## Размер: 261 строка

## Структура шаблона

### 1. Состояния загрузки

```html
<div *ngIf="loading">Загрузка...</div>
<div *ngIf="!loading && notFound">Отчет не найден</div>
<div *ngIf="!loading && item as r">
  <!-- Основной контент -->
</div>
```

**Паттерн:** Условный рендеринг с  приоритетами (loading → notFound → content)

### 2. Заголовок и навигация

```html
<div class="report__header">
  <button class="btn-back" (click)="back()">Назад к списку</button>
  <h2 class="report__title">{{ r.name }}</h2>
</div>

<div class="page-actions">
  <button class="btn btn-primary" [routerLink]="['/report/edit', uuid]">Редактировать</button>
</div>
```

### 3. Основная информация (meta)

```html
<section class="card">
  <div class="meta">
    <div class="meta__item">
      <span class="meta__label">ID</span>
      <span class="meta__value">{{ r.id }}</span>
    </div>
    <div class="meta__item">
      <span class="meta__label">Статус</span>
      <span class="meta__value">{{ getStatusLabel(r.status) }}</span>
    </div>
    <div class="meta__item">
      <span class="meta__label">Создан</span>
      <span class="meta__value">{{ r.items.createdAt | date:'yyyy-MM-dd HH:mm' }}</span>
    </div>
  </div>
</section>
```

**Паттерн:** Структурированная мета-информация с labels и values

### 4. Таблица результатов нейросети

```html
<section class="card" *ngIf="r.items.analysis?.aiResults">
  <h3 class="section-title">Результаты анализа нейросетью</h3>
  <table mat-table [dataSource]="aiResultsData" class="mat-elevation-z1 full-width">
    <ng-container matColumnDef="name">
      <th mat-header-cell *matHeaderCellDef>Наименование реакции</th>
      <td mat-cell *matCellDef="let row">{{ row.name }}</td>
    </ng-container>

    <ng-container matColumnDef="count">
      <th mat-header-cell *matHeaderCellDef>Кол-во реакций на видео</th>
      <td mat-cell *matCellDef="let row" class="table-number">{{ row.count }}</td>
    </ng-container>

    <ng-container matColumnDef="totalDuration">
      <th mat-header-cell *matHeaderCellDef>Общая длительность реакций (сек)</th>
      <td mat-cell *matCellDef="let row" class="table-number">{{ row.totalDuration }}</td>
    </ng-container>

    <ng-container matColumnDef="averageDuration">
      <th mat-header-cell *matHeaderCellDef>Средняя продолжительность реакции (сек)</th>
      <td mat-cell *matCellDef="let row" class="table-number">{{ row.averageDuration | number:'1.2-2' }}</td>
    </ng-container>

    <tr mat-header-row *matHeaderRowDef="behaviorColumns"></tr>
    <tr mat-row *matRowDef="let row; columns: behaviorColumns;"></tr>
  </table>
</section>
```

**Ключевые особенности:**
- Optional chaining: `r.items.analysis?.aiResults`
- Number pipe с форматом: `| number:'1.2-2'` (минимум 1 цифра, 2 десятичных)
- Трансформированные данные: `aiResultsData` (BehaviorRow[])

### 5. Таблица сравнения

```html
<section class="card" *ngIf="r.items.analysis?.comparison">
  <h3 class="section-title">Сверка результатов и перепроверка</h3>
  <table mat-table [dataSource]="comparisonData">
    <ng-container matColumnDef="metric">
      <th mat-header-cell *matHeaderCellDef>Показатель</th>
      <td mat-cell *matCellDef="let row">{{ row.metric }}</td>
    </ng-container>

    <ng-container matColumnDef="value">
      <th mat-header-cell *matHeaderCellDef>Значение</th>
      <td mat-cell *matCellDef="let row" class="table-number">{{ row.value }}</td>
    </ng-container>

    <tr mat-header-row *matHeaderRowDef="comparisonColumns"></tr>
    <tr mat-row *matRowDef="let row; columns: comparisonColumns;"></tr>
  </table>

  <div class="summary-block" *ngIf="r.items.analysis?.comparison?.summary as summary">
    <h4 class="subsection-title">Резюме по итогу сравнения:</h4>
    <p class="summary">{{ summary }}</p>
  </div>
</section>
```

**Alias syntax:**
```html
*ngIf="r.items.analysis?.comparison?.summary as summary"
```
- Создаёт локальную переменную `summary`
- Упрощает доступ в блоке

### 6. Mat-expansion-panel для дополнительных данных

```html
<mat-expansion-panel *ngIf="ai.emotionSummary" class="card">
  <mat-expansion-panel-header>
    <mat-panel-title>
      <h3 class="section-title">Сводка по эмоциям</h3>
    </mat-panel-title>
  </mat-expansion-panel-header>

  <div class="emotion-grid">
    <div class="emotion-card" *ngFor="let emotion of ['anger', 'disgust', 'fear', 'happiness', 'sadness', 'surprise', 'neutral']">
      <div class="emotion-name">{{ getEmotionLabel(emotion) }}</div>
      <div class="emotion-stats" *ngIf="ai.emotionSummary[emotion] as stats">
        <div class="stat-row">
          <span class="stat-label">Среднее:</span>
          <span class="stat-value">{{ (stats.mean * 100) | number:'1.1-1' }}%</span>
        </div>
        <div class="stat-row">
          <span class="stat-label">Медиана:</span>
          <span class="stat-value">{{ (stats.median * 100) | number:'1.1-1' }}%</span>
        </div>
        <div class="stat-row">
          <span class="stat-label">Макс:</span>
          <span class="stat-value">{{ (stats.max * 100) | number:'1.1-1' }}%</span>
        </div>
      </div>
    </div>
  </div>
</mat-expansion-panel>
```

**Expansion panel:**
- Сворачиваемая секция для больших данных
- Улучшает UX - не перегружает интерфейс
- Material Design компонент

**Transformация в шаблоне:**
```html
{{ (stats.mean * 100) | number:'1.1-1' }}%
```
- `stats.mean` (0-1) → `* 100` → проценты
- `| number:'1.1-1'` → форматирование (1 до точки, 1 после)

### 7. Action Units (FACS) с ограничением

```html
<mat-expansion-panel *ngIf="ai.actionUnits && ai.actionUnits.length > 0">
  <mat-expansion-panel-header>
    <mat-panel-title>
      <h3>Action Units (Facial Action Coding System)</h3>
    </mat-panel-title>
    <mat-panel-description>
      Показаны первые 5 кадров из {{ ai.actionUnits.length }}
    </mat-panel-description>
  </mat-expansion-panel-header>

  <div class="au-frames">
    <div class="au-frame" *ngFor="let au of ai.actionUnits.slice(0, 5); trackBy: trackByIndex">
      <h4>Кадр {{ au.frame }}</h4>
      <div class="au-grid">
        <div class="au-item" *ngFor="let key of getAUKeys(au)">
          <span class="au-label">{{ key }}:</span>
          <span class="au-value">{{ au[key] | number:'1.2-2' }}</span>
        </div>
      </div>
    </div>
  </div>
</mat-expansion-panel>
```

**Slice в шаблоне:**
```html
*ngFor="let au of ai.actionUnits.slice(0, 5)"
```
- Ограничение до 5 элементов
- Предотвращает перегрузку UI большим количеством данных

**TrackBy для performance:**
```html
trackBy: trackByIndex
```
- Оптимизация перерендеринга
- Angular не пересоздаёт DOM если индекс не изменился

### 8. Экспорт данных

```html
<section class="card">
  <h3 class="section-title">Экспорт данных</h3>
  <div class="page-actions">
    <button class="btn btn-secondary" (click)="downloadJson()">
      <mat-icon>download</mat-icon>
      Скачать JSON
    </button>
  </div>
</section>
```

## Ключевые паттерны

**Optional chaining везде:**
```html
*ngIf="r.items.analysis?.aiResults"
*ngIf="r.items.analysis?.comparison?.summary as summary"
```

**Локализация через методы:**
```html
{{ getStatusLabel(r.status) }}
{{ getEmotionLabel(emotion) }}
{{ getTypeLabel(r.items.reportType) }}
```

**Number pipe formatting:**
```html
{{ value | number:'1.2-2' }}  // 1 цифра целая, 2 десятичных
{{ value | number:'1.1-1' }}  // 1 цифра целая, 1 десятичная
```

**Structural directives:**
```html
*ngIf="condition"
*ngFor="let item of items; trackBy: trackByFn"
*ngIf="value as alias"
```

## Визуальная иерархия

1. **Заголовок и навигация** - всегда видны
2. **Основная информация** - meta block
3. **Статус блок** - если pending/processing
4. **Результаты (обязательные)** - AI results, Human results, Comparison
5. **Детальные данные (опциональные)** - Expansion panels
   - Emotion summary
   - Transitions
   - Action Units
6. **Экспорт** - внизу страницы

## Responsive design considerations

```css
.emotion-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); }
.au-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(150px, 1fr)); }
```

## Заключение

Шаблон `detail.component.html` - комплексное представление отчёта с:
- Условным рендерингом множественных секций
- Material Design компонентами (tables, expansion panels)
- Оптимизацией производительности (trackBy, slice)
- Правильной локализацией и форматированием
- Прогрессивным раскрытием информации (expansion panels)

Центральный UI для анализа и визуализации результатов системы детекции поведения.
