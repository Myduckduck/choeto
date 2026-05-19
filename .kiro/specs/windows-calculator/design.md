# Design Document: Windows Calculator

## Overview

Веб-приложение «Калькулятор в стиле Windows» воспроизводит внешний вид и поведение классического калькулятора Windows (Windows Classic). Приложение реализуется как одностраничное SPA без серверной части — всё состояние хранится в памяти браузера (и частично в `localStorage` для истории).

### Технологический стек

- **Язык**: TypeScript
- **Фреймворк**: React 18 (функциональные компоненты + хуки)
- **Сборка**: Vite
- **Стили**: CSS Modules (без внешних UI-библиотек — для точного воспроизведения Windows Classic)
- **Тестирование**: Vitest + fast-check (property-based testing)
- **Хранилище**: `localStorage` для истории вычислений

### Ключевые решения

1. **Чистое ядро (pure core)**: вся логика калькулятора вынесена в чистые функции (`src/core/`), не зависящие от React. Это позволяет тестировать бизнес-логику без рендеринга.
2. **Конечный автомат состояний**: состояние калькулятора моделируется явным конечным автоматом с состояниями `IDLE`, `ENTERING_OPERAND`, `OPERATOR_ENTERED`, `RESULT`, `ERROR`. Переходы — чистые функции.
3. **Разделение ответственности**: UI-компоненты только отображают состояние и диспатчат события; вся логика — в ядре.

---

## Architecture

```mermaid
graph TD
    subgraph UI ["UI Layer (React)"]
        App["App Component"]
        Display["Display Component"]
        ButtonGrid["ButtonGrid Component"]
        HistoryPanel["HistoryPanel Component"]
        MemoryIndicator["MemoryIndicator Component"]
    end

    subgraph Core ["Core Layer (Pure TypeScript)"]
        StateMachine["Calculator State Machine\n(reducer)"]
        Arithmetic["Arithmetic Engine\n(pure functions)"]
        Formatter["Number Formatter"]
        HistoryManager["History Manager"]
        MemoryStore["Memory Store"]
    end

    subgraph Storage ["Storage Layer"]
        LocalStorage["localStorage\n(history persistence)"]
    end

    App -->|"useReducer(reducer, state)"| StateMachine
    App --> Display
    App --> ButtonGrid
    App --> HistoryPanel
    StateMachine --> Arithmetic
    StateMachine --> Formatter
    StateMachine --> HistoryManager
    StateMachine --> MemoryStore
    HistoryManager --> LocalStorage
```

### Поток данных

1. Пользователь нажимает кнопку или клавишу → генерируется `CalculatorAction`
2. `useReducer` передаёт действие в `calculatorReducer`
3. Редьюсер вызывает чистые функции ядра и возвращает новый `CalculatorState`
4. React перерисовывает только изменившиеся компоненты

---

## Components and Interfaces

### UI-компоненты

#### `App`
Корневой компонент. Хранит всё состояние через `useReducer`. Подключает обработчик клавиатуры через `useEffect`.

```typescript
function App(): JSX.Element
```

#### `Display`
Отображает текущее число, строку выражения и индикатор памяти.

```typescript
interface DisplayProps {
  value: string;          // текущее отображаемое число
  expression: string;     // строка выражения (напр. "12 + ")
  memoryActive: boolean;  // показывать ли индикатор "M"
}
function Display(props: DisplayProps): JSX.Element
```

#### `ButtonGrid`
Рендерит сетку кнопок 4×n. Каждая кнопка — компонент `CalcButton`.

```typescript
interface ButtonGridProps {
  onAction: (action: CalculatorAction) => void;
  activeKey: string | null; // для визуального эффекта нажатия
}
function ButtonGrid(props: ButtonGridProps): JSX.Element
```

#### `CalcButton`
Отдельная кнопка калькулятора с поддержкой визуального эффекта нажатия.

```typescript
interface CalcButtonProps {
  label: string;
  action: CalculatorAction;
  variant: 'digit' | 'operator' | 'memory' | 'clear' | 'equals';
  isActive: boolean;       // визуальный эффект нажатия
  rowSpan?: number;        // для кнопки "=" (rowSpan=2)
  onAction: (action: CalculatorAction) => void;
}
function CalcButton(props: CalcButtonProps): JSX.Element
```

#### `HistoryPanel`
Боковая панель с историей вычислений.

```typescript
interface HistoryPanelProps {
  entries: HistoryEntry[];
  isOpen: boolean;
  onSelect: (result: string) => void;
  onClear: () => void;
  onClose: () => void;
}
function HistoryPanel(props: HistoryPanelProps): JSX.Element
```

### Core-интерфейсы

#### `CalculatorAction` (дискриминированный union)

```typescript
type CalculatorAction =
  | { type: 'DIGIT'; digit: string }           // '0'–'9'
  | { type: 'DECIMAL' }                         // ','
  | { type: 'OPERATOR'; operator: Operator }    // '+' | '-' | '*' | '/'
  | { type: 'EQUALS' }
  | { type: 'CLEAR' }                           // C
  | { type: 'CLEAR_ENTRY' }                     // CE
  | { type: 'BACKSPACE' }                       // ⌫
  | { type: 'NEGATE' }                          // ±
  | { type: 'PERCENT' }                         // %
  | { type: 'RECIPROCAL' }                      // 1/x
  | { type: 'SQRT' }                            // √
  | { type: 'MEMORY_STORE' }                    // MS
  | { type: 'MEMORY_RECALL' }                   // MR
  | { type: 'MEMORY_ADD' }                      // M+
  | { type: 'MEMORY_SUBTRACT' }                 // M−
  | { type: 'MEMORY_CLEAR' }                    // MC
  | { type: 'HISTORY_OPEN' }
  | { type: 'HISTORY_CLOSE' }
  | { type: 'HISTORY_SELECT'; result: string }
  | { type: 'HISTORY_CLEAR' };
```

#### `CalculatorState`

```typescript
type CalculatorPhase =
  | 'IDLE'              // начальное состояние, отображается "0"
  | 'ENTERING_OPERAND'  // пользователь вводит число
  | 'OPERATOR_ENTERED'  // оператор нажат, ожидается второй операнд
  | 'RESULT'            // отображается результат после "="
  | 'ERROR';            // ошибка (деление на ноль, √ от отрицательного)

interface CalculatorState {
  phase: CalculatorPhase;
  displayValue: string;       // строка для отображения на дисплее
  firstOperand: number | null;
  operator: Operator | null;
  lastOperator: Operator | null;  // для повторного нажатия "="
  lastOperand: number | null;     // для повторного нажатия "="
  memory: number;
  history: HistoryEntry[];
  historyOpen: boolean;
  activeKey: string | null;       // для визуального эффекта нажатия
}
```

#### `HistoryEntry`

```typescript
interface HistoryEntry {
  id: string;           // UUID
  expression: string;   // "12 + 5"
  result: string;       // "17"
  timestamp: number;    // Date.now()
}
```

#### `Operator`

```typescript
type Operator = '+' | '-' | '*' | '/';
```

---

## Data Models

### Числовое представление

Все вычисления выполняются в `number` (IEEE 754 double precision, 64-bit). Это соответствует поведению оригинального калькулятора Windows.

**Ограничения:**
- Максимум 16 значимых цифр при вводе (Requirement 1.4)
- При превышении 16 цифр в результате — экспоненциальная нотация (Requirement 1.5)
- Диапазон: от `-9.999999999999999E+9999` до `9.999999999999999E+9999` (практически ограничен `Number.MAX_VALUE`)

### Форматирование чисел

```typescript
// Форматирует число для отображения на дисплее
function formatDisplay(value: number): string

// Парсит строку дисплея в число
function parseDisplay(display: string): number
```

Правила форматирования:
- Целые числа без десятичной точки: `"42"`, `"-7"`
- Числа с дробной частью: `"3,14"` (запятая как разделитель)
- Экспоненциальная нотация при > 16 значимых цифр: `"1,23456789012345E+16"`
- Ошибки: `"Деление на ноль"`, `"Недопустимый ввод"`

### Хранение истории

История сохраняется в `localStorage` под ключом `"windows-calculator-history"` как JSON-массив `HistoryEntry[]`. При загрузке приложения история восстанавливается. Максимум 20 записей (Requirement 6.2).

```typescript
// Загружает историю из localStorage
function loadHistory(): HistoryEntry[]

// Сохраняет историю в localStorage
function saveHistory(entries: HistoryEntry[]): void

// Добавляет запись, соблюдая лимит в 20 записей
function addHistoryEntry(
  entries: HistoryEntry[],
  entry: HistoryEntry
): HistoryEntry[]
```

### Состояние памяти

Память хранится только в `CalculatorState.memory` (в памяти браузера, не персистируется). Инициализируется `0` при запуске и после нажатия «C».

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Форматирование — round trip

*For any* числа в допустимом диапазоне (не NaN, не Infinity), включая отрицательные числа, форматирование числа в строку дисплея с последующим парсингом должно вернуть исходное число (с точностью до 16 значимых цифр). Числа, превышающие 16 значимых цифр, должны отображаться в экспоненциальной нотации.

**Validates: Requirements 1.4, 1.5, 1.6**

---

### Property 2: Ввод цифр корректно формирует число

*For any* состояния калькулятора в фазе `ENTERING_OPERAND` с числом, содержащим менее 16 значимых цифр, нажатие ненулевой цифры должно увеличить длину отображаемого числа ровно на 1; нажатие цифры при уже достигнутом лимите в 16 цифр должно оставить дисплей без изменений.

**Validates: Requirements 1.1, 1.4**

---

### Property 3: Десятичный разделитель — идемпотентность

*For any* строки дисплея, нажатие «,» должно добавить разделитель тогда и только тогда, когда строка ещё не содержит «,»; повторное нажатие «,» при уже существующем разделителе должно оставить дисплей без изменений.

**Validates: Requirements 1.2, 1.3**

---

### Property 4: Арифметика — корректность результата

*For any* двух чисел `a` и `b` и любого оператора `op` ∈ {+, −, ×} (и ÷ при `b ≠ 0`), результат вычисления `a op b` должен совпадать с математически ожидаемым значением в пределах точности IEEE 754 double.

**Validates: Requirements 2.2**

---

### Property 5: Деление на ноль всегда даёт ошибку

*For any* числа `a` (включая ноль), операция `a ÷ 0` должна переводить калькулятор в фазу `ERROR` и отображать сообщение об ошибке деления на ноль; то же применяется к операции `1/x` при `x = 0`.

**Validates: Requirements 2.5, 3.6**

---

### Property 6: Замена оператора до ввода второго операнда

*For any* двух операторов `op1` и `op2`, если `op2` нажат сразу после `op1` (без ввода второго операнда), то сохранённым оператором должен быть `op2`, а первый операнд должен остаться без изменений.

**Validates: Requirements 2.6**

---

### Property 7: Процент — корректность вычисления

*For any* первого операнда `A`, оператора и текущего операнда `B`, нажатие «%» должно установить отображаемое значение равным `A × B / 100`. *For any* одиночного операнда `B` без предшествующего оператора, нажатие «%» должно установить значение равным `B / 100`.

**Validates: Requirements 3.1, 3.2**

---

### Property 8: Смена знака — инволюция

*For any* числа `x` (включая ноль), двойное применение операции `±` должно вернуть исходное значение (`±(±x) = x`); для нуля значение должно оставаться нулём.

**Validates: Requirements 3.3, 3.4**

---

### Property 9: Обратное число — round trip

*For any* ненулевого числа `x`, `1 / (1 / x)` должно быть равно `x` (с точностью до 16 значимых цифр).

**Validates: Requirements 3.5**

---

### Property 10: Квадратный корень — корректность и обработка ошибок

*For any* неотрицательного числа `x`, `√x` должен вернуть значение `r` такое, что `r² ≈ x` (в пределах точности IEEE 754). *For any* отрицательного числа `x`, операция `√x` должна переводить калькулятор в фазу `ERROR`, сохраняя первый операнд и оператор без изменений.

**Validates: Requirements 3.7, 3.8**

---

### Property 11: Полный сброс (C) возвращает начальное состояние

*For any* состояния калькулятора (любая фаза, любые значения операндов, оператора, памяти), нажатие «C» должно вернуть состояние к начальному: фаза `IDLE`, дисплей «0», операнды и оператор сброшены, память равна нулю.

**Validates: Requirements 4.1, 5.10**

---

### Property 12: Backspace корректно удаляет последнюю цифру

*For any* строки дисплея длиннее одного символа в фазе `ENTERING_OPERAND`, нажатие «⌫» должно удалить последний символ и уменьшить длину строки ровно на 1; для строки из одного символа или «0» результат должен быть «0».

**Validates: Requirements 4.3, 4.4**

---

### Property 13: Memory Store → Memory Recall — round trip

*For any* числа `x`, после `MS` операция `MR` должна вернуть то же значение `x` на дисплей, независимо от текущего состояния ввода.

**Validates: Requirements 5.1, 5.2**

---

### Property 14: Арифметика памяти (M+, M−)

*For any* начального значения памяти `M` и текущего операнда `x` в допустимом диапазоне, после `M+` значение памяти должно быть равно `M + x`; после `M−` — равно `M − x`. Индикатор «M» должен отображаться тогда и только тогда, когда значение памяти не равно нулю.

**Validates: Requirements 5.4, 5.6, 5.9**

---

### Property 15: Очистка памяти (MC)

*For any* значения памяти, нажатие «MC» должно установить память в ноль и скрыть индикатор «M».

**Validates: Requirements 5.8, 5.9**

---

### Property 16: История — добавление записи при вычислении

*For any* списка истории с менее чем 20 записями и любого корректного вычисления, нажатие «=» должно увеличить длину истории ровно на 1, а новая запись должна содержать корректное выражение (первый операнд, оператор, второй операнд) и правильный результат.

**Validates: Requirements 6.1**

---

### Property 17: История — ограничение в 20 записей

*For any* списка истории ровно из 20 записей, добавление новой записи должно удалить самую старую запись и сохранить длину списка равной 20.

**Validates: Requirements 6.2**

---

### Property 18: Выбор записи из истории загружает результат

*For any* записи истории, выбор этой записи должен установить `displayValue` равным `result` этой записи и закрыть панель истории (`historyOpen = false`).

**Validates: Requirements 6.5**

---

### Property 19: Очистка истории

*For any* непустого списка истории, нажатие «Очистить историю» должно всегда возвращать пустой список.

**Validates: Requirements 6.6**

---

### Property 20: Клавиатурный ввод эквивалентен нажатию кнопок

*For any* клавиши из определённого набора маппинга (0–9, Enter, Escape, Backspace, +, −, *, /, «,», «.»), обработка события `keydown` должна производить то же изменение состояния калькулятора, что и нажатие соответствующей экранной кнопки.

**Validates: Requirements 8.1, 8.2, 8.3, 8.4, 8.5, 8.6**

---

## Error Handling

### Типы ошибок

| Ошибка | Триггер | Сообщение на дисплее | Поведение |
|--------|---------|----------------------|-----------|
| Деление на ноль | `a ÷ 0`, `1/0` | `"Деление на ноль"` | Фаза `ERROR`, сброс Expression; для `1/x` — сохраняет первый операнд и оператор |
| Недопустимый ввод | `√` от отрицательного | `"Недопустимый ввод"` | Фаза `ERROR`, сохраняет первый операнд и оператор |
| Переполнение памяти | `M+`/`M−` за пределами диапазона | Индикатор ошибки | Память не изменяется |

### Восстановление из ошибки

- Нажатие «C» из фазы `ERROR` → полный сброс в `IDLE`
- Нажатие «CE» из фазы `ERROR` → сброс текущего операнда, сохранение первого операнда и оператора (для ошибок `1/x` и `√`)
- Нажатие цифры из фазы `ERROR` → начало нового ввода (как после «CE»)

### Граничные случаи

- `0 ÷ 0` → ошибка деления на ноль
- `√0` → результат `0` (не ошибка)
- `1/x` при `x = 0` → ошибка деления на ноль
- Ввод более 16 цифр → лишние цифры игнорируются (не ошибка)
- `M+`/`M−` при переполнении → память не изменяется, показывается индикатор ошибки

---

## Testing Strategy

### Подход

Используется двойная стратегия тестирования:
- **Unit-тесты** (Vitest): конкретные примеры, граничные случаи, интеграция компонентов
- **Property-based тесты** (Vitest + fast-check): универсальные свойства для всех допустимых входных данных

### Структура тестов

```
src/
  core/
    __tests__/
      formatter.test.ts        # unit + property тесты форматирования
      arithmetic.test.ts       # unit + property тесты арифметики
      reducer.test.ts          # unit тесты конечного автомата
      history.test.ts          # unit + property тесты истории
      memory.test.ts           # unit + property тесты памяти
  components/
    __tests__/
      Display.test.tsx         # snapshot + unit тесты компонента
      ButtonGrid.test.tsx      # unit тесты взаимодействия
      HistoryPanel.test.tsx    # unit тесты панели истории
  __tests__/
    integration.test.ts        # интеграционные тесты полного потока
```

### Property-based тесты (fast-check)

Каждый property-тест запускается минимум **100 итераций**.

Теги для трассировки:
- `Feature: windows-calculator, Property 1: format round trip`
- `Feature: windows-calculator, Property 4: addition commutativity`
- и т.д.

```typescript
// Пример property-теста (Property 1)
import fc from 'fast-check';
import { formatDisplay, parseDisplay } from '../formatter';

test('Property 1: format round trip', () => {
  // Feature: windows-calculator, Property 1: format round trip
  fc.assert(
    fc.property(
      fc.double({ noNaN: true, noDefaultInfinity: true }),
      (n) => {
        const formatted = formatDisplay(n);
        const parsed = parseDisplay(formatted);
        return Math.abs(parsed - n) / (Math.abs(n) || 1) < 1e-15;
      }
    ),
    { numRuns: 100 }
  );
});
```

### Unit-тесты

Фокус unit-тестов:
- Конкретные примеры: `2 + 2 = 4`, `10 ÷ 3 = 3,3333333333333`
- Граничные случаи: деление на ноль, `√0`, `1/0`, ввод 16+ цифр
- Переходы состояний: `IDLE → ENTERING_OPERAND → OPERATOR_ENTERED → RESULT`
- Клавиатурный ввод: маппинг клавиш на действия

### Интеграционные тесты

- Полный цикл вычисления с проверкой истории
- Сохранение и восстановление истории из `localStorage`
- Взаимодействие памяти с вычислениями
- Клавиатурный ввод с визуальным эффектом нажатия
