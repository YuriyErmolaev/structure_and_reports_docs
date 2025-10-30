# Документация по компонентам отчетов

## Обзор

Раздел отчетов состоит из трех основных компонентов:

1. **ListComponent** - список всех отчетов с сортировкой
2. **DetailComponent** - детальный просмотр отчета с результатами анализа
3. **WizardComponent** - мастер создания нового отчета

Файлы находятся в `/src/app/pages/report/`:
- `list/list.component.ts` + `.html` + `.css`
- `detail/detail.component.ts` + `.html` + `.css`
- `wizard/wizard.component.ts` + `.html` + `.css`

## ListComponent - список отчетов

Файл: `/src/app/pages/report/list/list.component.ts`

### Декоратор @Component

```typescript
@Component({
  selector: 'app-report-list',
  standalone: true,
  imports: [CommonModule, MatTableModule, MatButtonModule, MatIconModule, MatSortModule, RouterModule],
  templateUrl: './list.component.html',
  styleUrls: ['./list.component.css']
})
```

**Синтаксис @Component:**

Angular декоратор для определения компонента.

**Параметры:**

- `selector: 'app-report-list'` - CSS селектор для использования в шаблонах
  ```html
  <app-report-list></app-report-list>
  ```

- `standalone: true` - компонент не требует NgModule
  - Новый подход Angular (с версии 14+)
  - Упрощает структуру приложения

- `imports: [...]` - модули/компоненты для использования в шаблоне
  - `CommonModule` - базовые директивы (ngIf, ngFor)
  - `MatTableModule` - Material таблица
  - `MatSortModule` - сортировка для таблицы
  - `RouterModule` - навигация

- `templateUrl` - путь к HTML шаблону
- `styleUrls` - массив CSS файлов

### Свойства класса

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
}
```

**implements OnInit:**

TypeScript интерфейс, требует реализацию метода `ngOnInit()`.

**displayedColumns:**

```typescript
displayedColumns: string[] = ['id', 'name', ...];
```

Определяет какие колонки отображать в таблице и в каком порядке.

**@ViewChild декоратор:**

```typescript
@ViewChild(MatSort, { static: true }) sort!: MatSort;
```

Получает ссылку на дочерний компонент/директиву из шаблона.

- `MatSort` - тип директивы для поиска
- `{ static: true }` - доступно в `ngOnInit()` (до рендеринга)
- `!` - non-null assertion, говорит TypeScript что значение точно будет

**private vs public:**

```typescript
private originalData: Report[] = [];
dataSource: Report[] = [];
```

- `private` - доступно только внутри класса
- без модификатора (public) - доступно в шаблоне

**readonly в constructor:**

```typescript
private readonly dataService: ReportDataService
```

- `readonly` - свойство не может быть переназначено после инициализации
- Защита от случайных изменений

### Метод ngOnInit()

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

**Lifecycle hook:**

`ngOnInit()` вызывается Angular после инициализации компонента.

**Подписка на событие сортировки:**

```typescript
this.sort.sortChange.subscribe(() => this.applySort());
```

- `sortChange` - Observable, эмитит при клике на заголовок колонки
- `subscribe()` - подписываемся на события
- `() => this.applySort()` - arrow function, вызывает метод

**Загрузка данных:**

```typescript
this.dataService.getAll().subscribe(reports => {
  this.originalData = reports;
  this.applySort();
});
```

Подписываемся на Observable:
1. Получаем массив отчетов
2. Сохраняем в `originalData`
3. Применяем сортировку

### Методы навигации

```typescript
openDetails(row: Report): void {
  this.router.navigate(['/report', row.uuid]);
}

onView(row: Report): void {
  console.log('[ReportList] View clicked:', row.uuid);
  this.openDetails(row);
}

onShare(row: Report): void {
  console.log('[ReportList] Share clicked:', row.uuid);
}

onDownload(row: Report): void {
  console.log('[ReportList] Download PDF clicked:', row.uuid);
}
```

**Router.navigate():**

```typescript
this.router.navigate(['/report', row.uuid]);
```

Программная навигация:
- Массив сегментов URL
- `['/report', row.uuid]` → `/report/abc-123-def`

**Логика:**

- `openDetails()` - переход на страницу детального просмотра
- `onView()` - обработчик кнопки "Просмотр"
- `onShare()` - заглушка для функции "Поделиться"
- `onDownload()` - заглушка для функции "Скачать PDF"

### Метод applySort()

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

**Проверка наличия сортировки:**

```typescript
if (!this.sort || !this.sort.active || this.sort.direction === '') {
  this.dataSource = [...this.originalData];
  return;
}
```

Если сортировка не установлена, возвращает оригинальные данные.

**Получение параметров сортировки:**

```typescript
const active = this.sort.active; // название колонки
const direction = this.sort.direction === 'asc' ? 1 : -1; // направление
```

- `active` - имя колонки ('id', 'name', etc.)
- `direction` - 'asc' (возрастание) или 'desc' (убывание)
- Множитель `1` или `-1` для переворота результата сравнения

**Извлечение значений для сравнения:**

```typescript
if (active === 'reportType') {
  valA = a.items.reportType;
  valB = b.items.reportType;
}
```

Некоторые поля находятся внутри `items`, поэтому нужна специальная логика.

**Optional chaining:**

```typescript
a.items.interviewUuids?.length || 0
```

- `?.` - если `interviewUuids` undefined, вернет undefined
- `|| 0` - если undefined, использует 0

**Type assertion:**

```typescript
valA = (a as any)[active];
```

- `as any` - отключает проверку типов TypeScript
- `[active]` - динамический доступ к свойству по имени

**Array.sort():**

```typescript
[...this.originalData].sort((a, b) => {
  return this.compare(valA, valB) * direction;
})
```

- Создает копию массива через `[...]`
- `sort()` принимает функцию сравнения
- Возвращает: < 0 (a перед b), 0 (равны), > 0 (b перед a)
- Умножение на `direction` переворачивает порядок

### Метод compare()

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

**Логика:**

1. Обработка null/undefined:
   ```typescript
   if (a == null && b == null) return 0; // оба null
   if (a == null) return -1; // a перед b
   if (b == null) return 1; // b перед a
   ```

2. Сравнение чисел:
   ```typescript
   if (typeof a === 'number' && typeof b === 'number') return a - b;
   ```

3. Попытка сравнения как дат:
   ```typescript
   const da = new Date(a as any).getTime();
   const db = new Date(b as any).getTime();
   if (!isNaN(da) && !isNaN(db)) return da - db;
   ```
   - `getTime()` возвращает timestamp (миллисекунды)
   - `isNaN()` проверяет корректность даты

4. Сравнение как строк:
   ```typescript
   return String(a).localeCompare(String(b));
   ```
   - `String()` приводит к строке
   - `localeCompare()` сравнивает с учетом локали

### Шаблон list.component.html

```html
<div class="page-actions">
  <button class="btn btn-primary" [routerLink]="['/report/create']">Создать</button>
</div>

<div class="table-wrap">
  <table mat-table [dataSource]="dataSource" matSort class="mat-elevation-z1 full-width">
    <ng-container matColumnDef="id">
      <th mat-header-cell *matHeaderCellDef mat-sort-header="id">ID</th>
      <td mat-cell *matCellDef="let row">{{ row.id }}</td>
    </ng-container>

    <ng-container matColumnDef="name">
      <th mat-header-cell *matHeaderCellDef mat-sort-header="name">Название</th>
      <td mat-cell *matCellDef="let row">{{ row.name }}</td>
    </ng-container>

    <ng-container matColumnDef="reportType">
      <th mat-header-cell *matHeaderCellDef mat-sort-header="reportType">Тип</th>
      <td mat-cell *matCellDef="let row">{{ row.items.reportType === 'single' ? 'Одиночный' : 'Датасет' }}</td>
    </ng-container>

    <ng-container matColumnDef="interviewCount">
      <th mat-header-cell *matHeaderCellDef mat-sort-header="interviewCount">Интервью</th>
      <td mat-cell *matCellDef="let row" class="table-number">{{ row.items.interviewUuids?.length || 0 }}</td>
    </ng-container>

    <ng-container matColumnDef="status">
      <th mat-header-cell *matHeaderCellDef mat-sort-header="status">Статус</th>
      <td mat-cell *matCellDef="let row">
        <span [class]="'status-badge status-' + row.status">
          {{ row.status === 'pending' ? 'Ожидание' :
             row.status === 'processing' ? 'Обработка' :
             row.status === 'ready' ? 'Готов' : 'Ошибка' }}
        </span>
      </td>
    </ng-container>

    <ng-container matColumnDef="createdAt">
      <th mat-header-cell *matHeaderCellDef mat-sort-header="createdAt">Дата создания</th>
      <td mat-cell *matCellDef="let row" class="table-number">{{ row.items.createdAt | date:'yyyy-MM-dd HH:mm' }}</td>
    </ng-container>

    <ng-container matColumnDef="actions">
      <th mat-header-cell *matHeaderCellDef>Actions</th>
      <td mat-cell *matCellDef="let row" class="table-actions">
        <button mat-icon-button aria-label="View" (click)="$event.stopPropagation(); onView(row)">
          <mat-icon>visibility</mat-icon>
        </button>
        <button mat-icon-button aria-label="Share" (click)="$event.stopPropagation(); onShare(row)">
          <mat-icon>ios_share</mat-icon>
        </button>
        <button mat-icon-button aria-label="Download" (click)="$event.stopPropagation(); onDownload(row)">
          <mat-icon>download</mat-icon>
        </button>
      </td>
    </ng-container>

    <tr mat-header-row *matHeaderRowDef="displayedColumns"></tr>
    <tr mat-row *matRowDef="let row; columns: displayedColumns;" class="clickable" (click)="openDetails(row)"></tr>
  </table>
</div>
```

**Ключевые синтаксисы:**

1. **Property binding:**
   ```html
   [routerLink]="['/report/create']"
   [dataSource]="dataSource"
   ```
   - Квадратные скобки `[]` - привязка к свойству
   - Выражение справа выполняется как TypeScript

2. **Interpolation:**
   ```html
   {{ row.id }}
   {{ row.items.reportType === 'single' ? 'Одиночный' : 'Датасет' }}
   ```
   - Двойные фигурные скобки `{{ }}` - вывод значения
   - Поддерживает выражения TypeScript

3. **Structural directives:**
   ```html
   *matHeaderCellDef
   *matCellDef="let row"
   ```
   - Звездочка `*` - структурная директива
   - `let row` - создает локальную переменную

4. **Event binding:**
   ```html
   (click)="onView(row)"
   ```
   - Круглые скобки `()` - привязка к событию
   - Вызывает метод компонента

5. **Dynamic classes:**
   ```html
   [class]="'status-badge status-' + row.status"
   ```
   - Конкатенация строк для формирования CSS класса
   - Результат: `status-badge status-ready`

6. **Pipes:**
   ```html
   {{ row.items.createdAt | date:'yyyy-MM-dd HH:mm' }}
   ```
   - Символ `|` - pipe для преобразования значения
   - `date` - встроенный pipe Angular
   - `'yyyy-MM-dd HH:mm'` - формат

7. **Event.stopPropagation():**
   ```html
   (click)="$event.stopPropagation(); onView(row)"
   ```
   - `$event` - объект события DOM
   - Предотвращает всплытие клика к родительскому элементу
   - Нужно чтобы клик на кнопку не вызывал `openDetails()`

## DetailComponent - детальный просмотр

Файл: `/src/app/pages/report/detail/detail.component.ts`

### Свойства

```typescript
export class DetailComponent implements OnInit {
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
}
```

**Логика:**

- `uuid` - идентификатор отчета из URL
- `item` - загруженный отчет
- `loading` и `notFound` - состояния UI
- Массивы `*Data` - подготовленные данные для таблиц
- Массивы `*Columns` - колонки таблиц

### ngOnInit() - загрузка и трансформация

```typescript
ngOnInit(): void {
  this.uuid = this.route.snapshot.paramMap.get('uuid') || '';
  console.log('[detail] Component initialized with UUID:', this.uuid);

  this.dataService.getByUuid(this.uuid).subscribe(report => {
    console.log('[detail] ========== RECEIVED UPDATE ==========');
    console.log('[detail] Report UUID:', report?.uuid);
    console.log('[detail] Status:', report?.status);
    console.log('[detail] Has analysis:', !!report?.items.analysis);

    this.item = report || null;
    this.notFound = !this.item;
    this.loading = false;

    if (this.item) {
      // Заполняем таблицу результатов нейросети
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

      // Аналогично для humanResults и comparison...
    }
  });
}
```

**ActivatedRoute:**

```typescript
this.uuid = this.route.snapshot.paramMap.get('uuid') || '';
```

- `route.snapshot` - текущее состояние маршрута
- `paramMap` - карта параметров URL
- `get('uuid')` - получение параметра по имени

Для URL `/report/abc-123` → `uuid = 'abc-123'`

**Optional chaining:**

```typescript
!!report?.items.analysis
```

- `report?.items` - если report null, вернет undefined
- `!!` - двойное отрицание, преобразует в boolean

**Трансформация данных:**

```typescript
this.aiResultsData = [
  {
    name: 'Аффилиативное поведение',
    count: ai.affiliativeBehavior.count,
    totalDuration: ai.affiliativeBehavior.totalDuration,
    averageDuration: ai.affiliativeBehavior.averageDuration
  },
  ...
];
```

Преобразует `AnalysisResults` в плоскую структуру `BehaviorRow[]` для таблицы.

### Вспомогательные методы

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

getTypeLabel(type: string): string {
  return type === 'single' ? 'Одиночный' : 'Датасет';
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

**Паттерн маппинга:**

Используется объект как словарь для преобразования значений.

**Логика fallback:**

```typescript
return labels[status] || status;
```

Если перевод не найден, возвращает оригинальное значение.

### Метод downloadJson()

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

  console.log('[detail] Downloaded JSON for report:', this.item.id);
}
```

**JSON.stringify():**

```typescript
const json = JSON.stringify(this.item, null, 2);
```

- Первый аргумент - объект
- Второй - replacer (null = все поля)
- Третий - отступ для форматирования (2 пробела)

**Blob:**

```typescript
const blob = new Blob([json], { type: 'application/json' });
```

Blob - объект файла в памяти браузера.

**Object URL:**

```typescript
const url = window.URL.createObjectURL(blob);
```

Создает временный URL для blob.

**Программное скачивание:**

```typescript
const link = document.createElement('a');
link.href = url;
link.download = `report-${this.item.id}.json`;
link.click();
```

Создает невидимую ссылку и программно кликает.

**Очистка:**

```typescript
window.URL.revokeObjectURL(url);
```

Освобождает память, удаляя temporary URL.

## WizardComponent - создание отчета

Файл: `/src/app/pages/report/wizard/wizard.component.ts`

### Формы и данные

```typescript
export class WizardComponent implements OnInit {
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
}
```

**FormGroup:**

Angular класс для управления группой связанных форм-контролов.

**SelectionModel:**

Angular CDK класс для управления выбором элементов:
- Первый аргумент `true` - множественный выбор
- Второй аргумент `[]` - начальный выбор

**crypto.randomUUID():**

Browser API для генерации UUID v4.

### constructor() - инициализация форм

```typescript
constructor(
  private readonly fb: FormBuilder,
  private readonly router: Router,
  private readonly http: HttpClient,
  private readonly reportService: ReportDataService
) {
  this.basicInfoForm = this.buildFormFromSchema(addReportSchema);

  this.interviewSelectionForm = this.fb.group({
    selectedInterviews: [[], Validators.required]
  });

  this.behaviorPatternsForm = this.fb.group({
    patterns: [JSON.parse(JSON.stringify(behaviorPatternsData))]
  });
}
```

**FormBuilder:**

Angular сервис для создания форм.

**fb.group():**

```typescript
this.fb.group({
  selectedInterviews: [[], Validators.required]
})
```

Создает FormGroup:
- Ключ - имя контрола
- Значение - массив `[начальное значение, валидаторы]`

**Validators.required:**

Встроенный валидатор Angular, требует непустое значение.

**Deep clone через JSON:**

```typescript
JSON.parse(JSON.stringify(behaviorPatternsData))
```

Создает глубокую копию объекта:
1. `JSON.stringify()` - сериализует в строку
2. `JSON.parse()` - парсит обратно в объект

Предотвращает мутацию оригинального объекта.

### Метод buildFormFromSchema()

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

**Логика:**

1. Итерация по свойствам JSON схемы:
   ```typescript
   for (const key in props)
   ```

2. Извлечение default значения:
   ```typescript
   const defaultValue = field.default !== undefined ? field.default : '';
   ```

3. Создание валидаторов:
   ```typescript
   if (schema.required && schema.required.includes(key)) {
     validators.push(Validators.required);
   }
   ```

4. Формирование конфига:
   ```typescript
   formConfig[key] = [defaultValue, validators];
   ```

5. Алиас для reportType:
   ```typescript
   if (formConfig.subtype) {
     formConfig.reportType = formConfig.subtype;
   }
   ```

**Результат:**

Автоматически генерирует Angular форму из JSON Schema.

### ngOnInit() - подписки

```typescript
ngOnInit(): void {
  this.generateHumanReadableId();

  this.loadInterviews();

  this.basicInfoForm.get('reportType')?.valueChanges.subscribe(type => {
    this.interviewSelection.clear();
    this.interviewSelectionForm.patchValue({ selectedInterviews: [] });

    this.interviewSelection = new SelectionModel<InterviewRow>(type === 'dataset', []);
  });

  this.interviewSelection.changed.subscribe(() => {
    const selectedUuids = this.interviewSelection.selected.map(i => i.uuid);
    this.interviewSelectionForm.patchValue({ selectedInterviews: selectedUuids });
  });
}
```

**valueChanges Observable:**

```typescript
this.basicInfoForm.get('reportType')?.valueChanges
```

Observable, эмитит при каждом изменении значения контрола.

**Логика переключения режима выбора:**

```typescript
this.interviewSelection = new SelectionModel<InterviewRow>(type === 'dataset', []);
```

- Если `type === 'dataset'` → `true` → множественный выбор
- Если `type === 'single'` → `false` → одиночный выбор

**SelectionModel.changed:**

```typescript
this.interviewSelection.changed.subscribe(() => {
  const selectedUuids = this.interviewSelection.selected.map(i => i.uuid);
  this.interviewSelectionForm.patchValue({ selectedInterviews: selectedUuids });
});
```

Синхронизирует SelectionModel с FormControl.

### Метод onSubmit() - создание отчета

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

    const processingDelay = Math.floor(Math.random() * 3000) + 3000;

    setTimeout(() => {
      this.reportService.generateAnalysisForReport(interviewUuids, patterns).subscribe({
        next: (analysis) => {
          const completedAt = new Date().toISOString();
          const generationDuration = Math.floor((new Date(completedAt).getTime() - new Date(createdAt).getTime()) / 1000);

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

    this.router.navigate(['/report/list']);
  } else {
    this.basicInfoForm.markAllAsTouched();
    this.interviewSelectionForm.markAllAsTouched();
    this.behaviorPatternsForm.markAllAsTouched();
  }
}
```

**Валидация:**

```typescript
const allValid =
  this.basicInfoForm.valid &&
  this.interviewSelectionForm.valid &&
  this.behaviorPatternsForm.valid;
```

Проверяет валидность всех форм.

**Создание в два этапа:**

1. **Pending состояние:**
   ```typescript
   const pendingPayload = { status: 'pending', ... };
   this.reportService.update(pendingPayload as any).subscribe();
   ```
   Создает отчет в статусе "Ожидание".

2. **Ready состояние:**
   ```typescript
   setTimeout(() => {
     this.reportService.generateAnalysisForReport(...).subscribe({
       next: (analysis) => {
         const readyPayload = { status: 'ready', analysis, ... };
         this.reportService.update(readyPayload as any).subscribe();
       }
     });
   }, processingDelay);
   ```
   Через задержку генерирует анализ и обновляет отчет.

**setTimeout:**

```typescript
setTimeout(() => { ... }, processingDelay);
```

JavaScript функция для отложенного выполнения:
- Первый аргумент - функция
- Второй - задержка в миллисекундах

**Spread operator:**

```typescript
const readyPayload = {
  ...pendingPayload,
  status: 'ready',
  items: {
    ...pendingPayload.items,
    analysis: analysis
  }
};
```

Создает новый объект, копируя и переопределяя поля.

**Навигация:**

```typescript
this.router.navigate(['/report/list']);
```

Немедленно переходит на список, не дожидаясь генерации.

**markAllAsTouched():**

```typescript
this.basicInfoForm.markAllAsTouched();
```

Помечает все контролы как "тронутые", активирует отображение ошибок валидации.

## Принципы организации компонентов

1. **Разделение ответственности:**
   - List - отображение коллекции
   - Detail - отображение одного элемента
   - Wizard - создание нового элемента

2. **Реактивность через Observable:**
   - Все данные через Observable
   - Автоматическое обновление UI

3. **Реактивные формы:**
   - FormGroup/FormControl
   - Валидация на уровне схем
   - Синхронизация состояния

4. **Трансформация данных:**
   - Модели → UI структуры
   - Плоские таблицы из вложенных объектов

5. **Асинхронные операции:**
   - setTimeout для имитации обработки
   - Observable subscribe для реакции на результат

6. **Material Design:**
   - Готовые компоненты (Table, Sort, Icons)
   - Единообразный UI
