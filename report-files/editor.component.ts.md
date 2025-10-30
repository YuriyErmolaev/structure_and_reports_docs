# Документация: editor.component.ts

## Расположение

```
src/app/pages/report/editor/editor.component.ts
```

## Назначение

EditorComponent - компонент редактирования существующего отчёта. Использует двухшаговую форму с Material Stepper для изменения базовой информации и дополнительных свойств отчёта.

## Размер: ~150 строк

## Структура форм

```typescript
stepOneForm: FormGroup;  // Базовая информация: subject, interviewer, date
stepTwoForm: FormGroup;  // Дополнительно: score, status, summary, tags
```

## Инициализация форм

```typescript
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
```

**Валидация:**
- Required fields: subject, interviewer, date, status
- Score range: 0-100
- Tags: comma-separated string

## Lifecycle

```typescript
ngOnInit(): void {
  this.route.paramMap.subscribe(async params => {
    this.uuid = params.get('uuid');
    await this.prefillFromUuid(this.uuid);
  });
}
```

**Последовательность:**
1. Получение UUID из route params
2. Загрузка данных отчёта
3. Предзаполнение форм текущими значениями

## Ключевые методы

**canSave:**
```typescript
get canSave(): boolean {
  return this.stepOneForm.valid && this.stepTwoForm.valid && this.hasChanges();
}
```
- Обе формы валидны
- Есть несохранённые изменения

**resetToLoaded:**
```typescript
async resetToLoaded(): Promise<void> {
  if (!this.loadedSnapshot) {
    // reset to empty
  } else {
    // reset to loaded values
    this.stepOneForm.reset({ ... });
    this.stepTwoForm.reset({ ... });
  }
  this.stepOneForm.markAsPristine();
}
```
- Откат изменений к загруженным значениям
- Сброс dirty state

## Паттерны

- **Reactive Forms** с валидацией
- **Pristine/Dirty tracking** для определения изменений
- **Snapshot pattern** - сохранение исходных данных
- **Two-step editing** через Material Stepper
- **Route params** для получения UUID

## Используемые модули

- **ReactiveFormsModule** - формы
- **MatStepperModule** - двухшаговый процесс
- **MatDatepickerModule** - выбор даты
- **MatSelectModule** - dropdown для status

## Заключение

EditorComponent - компонент для редактирования отчётов с:
- Двухшаговым процессом редактирования
- Валидацией форм
- Tracking изменений
- Возможностью отката
- Material Design компонентами
