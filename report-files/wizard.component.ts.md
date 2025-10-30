# Документация: wizard.component.ts

## Расположение

```
src/app/pages/report/wizard/wizard.component.ts
```

## Назначение

WizardComponent - многошаговый мастер создания отчёта с использованием Material Stepper. Проводит пользователя через процесс настройки отчёта: базовая информация → выбор интервью → настройка паттернов поведения → подтверждение.

## Ключевые формы

```typescript
basicInfoForm: FormGroup;         // Шаг 1: название, тип, статус
interviewSelectionForm: FormGroup; // Шаг 2: выбор интервью
behaviorPatternsForm: FormGroup;   // Шаг 3: паттерны анализа
```

## Построение формы из схемы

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

**Ключевые особенности:**
- Динамическое построение FormGroup из addReportSchema
- Автоматическое добавление валидаторов на основе схемы
- Default values из схемы

## Выбор интервью с SelectionModel

```typescript
interviewSelection = new SelectionModel<InterviewRow>(true, []);
```

**Параметры:**
- `true` - multi-selection (для dataset отчётов)
- `[]` - начальный пустой выбор

**Переключение single/dataset:**
```typescript
this.basicInfoForm.get('reportType')?.valueChanges.subscribe(type => {
  this.interviewSelection.clear();
  this.interviewSelection = new SelectionModel<InterviewRow>(type === 'dataset', []);
});
```

## Основные методы

**generateHumanReadableId():**
```typescript
generateHumanReadableId(): void {
  const timestamp = Date.now().toString().slice(-6);
  this.reportId = `RPT-${timestamp}`;
}
```
- Генерирует ID вида: `RPT-284800`
- Последние 6 цифр timestamp

**get summaryItems():**
Создаёт массив WizardSummaryItem[] для финального подтверждения - отображает все выбранные настройки перед созданием отчёта.

## Используемые модули

- **MatStepperModule** - многошаговая навигация
- **ReactiveFormsModule** - реактивные формы
- **SelectionModel** (CDK) - управление выбором интервью
- **WizardLayoutComponent** - кастомный layout wrapper
- **AutofillSyncDirective** - синхронизация с браузерным autofill

## Паттерны

- **Schema-driven forms** - построение из JSON Schema
- **Multi-step wizard** - MatStepper с 4 шагами
- **Reactive forms** - FormBuilder, FormGroup
- **CDK SelectionModel** - для checkbox selection
- **Form validation** - на основе схемы

## Заключение

WizardComponent - комплексный UI для пошагового создания отчётов с:
- Динамическими формами из схем
- Выбором интервью (single/multiple)
- Настройкой паттернов поведения
- Финальным подтверждением
- Material Design UX patterns
