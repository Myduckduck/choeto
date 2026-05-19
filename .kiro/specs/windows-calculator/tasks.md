# Implementation Tasks: Windows Calculator

## Task 1: Инициализация проекта (Vite + React + TypeScript)
- [ ] 1.1 Создать проект через `npm create vite@latest` с шаблоном `react-ts`
- [ ] 1.2 Установить зависимости: `vitest`, `@testing-library/react`, `fast-check`, `@vitejs/plugin-react`
- [ ] 1.3 Настроить `vite.config.ts` с поддержкой CSS Modules и Vitest
- [ ] 1.4 Настроить `tsconfig.json` (strict mode)
- [ ] 1.5 Очистить шаблонный код (`App.tsx`, `index.css`)

## Task 2: Core — типы и интерфейсы
- [ ] 2.1 Создать `src/core/types.ts` — `CalculatorAction`, `CalculatorState`, `CalculatorPhase`, `Operator`, `HistoryEntry`

## Task 3: Core — форматирование чисел
- [ ] 3.1 Создать `src/core/formatter.ts` — `formatDisplay()`, `parseDisplay()`
- [ ] 3.2 Написать тесты `src/core/__tests__/formatter.test.ts` (unit + property, Property 1–3)

## Task 4: Core — арифметический движок
- [ ] 4.1 Создать `src/core/arithmetic.ts` — `compute(a, op, b)`
- [ ] 4.2 Написать тесты `src/core/__tests__/arithmetic.test.ts` (unit + property, Property 4–5)

## Task 5: Core — редьюсер (конечный автомат)
- [ ] 5.1 Создать `src/core/reducer.ts` — `calculatorReducer(state, action)`
- [ ] 5.2 Реализовать все переходы: DIGIT, DECIMAL, OPERATOR, EQUALS, CLEAR, CLEAR_ENTRY, BACKSPACE, NEGATE, PERCENT, RECIPROCAL, SQRT
- [ ] 5.3 Написать тесты `src/core/__tests__/reducer.test.ts` (Property 6–12)

## Task 6: Core — память и история
- [ ] 6.1 Создать `src/core/history.ts` — `addHistoryEntry()`, `loadHistory()`, `saveHistory()`
- [ ] 6.2 Реализовать memory-действия в редьюсере (MEMORY_STORE, MEMORY_RECALL, M+, M−, MC)
- [ ] 6.3 Написать тесты `src/core/__tests__/history.test.ts` и `memory.test.ts` (Property 13–19)

## Task 7: UI — компонент Display
- [ ] 7.1 Создать `src/components/Display/Display.tsx` и `Display.module.css`
- [ ] 7.2 Реализовать: дисплей числа, строку выражения, индикатор «M»

## Task 8: UI — компонент CalcButton
- [ ] 8.1 Создать `src/components/CalcButton/CalcButton.tsx` и `CalcButton.module.css`
- [ ] 8.2 Реализовать варианты: digit, operator, memory, clear, equals
- [ ] 8.3 Реализовать визуальный эффект нажатия (100–300 мс)

## Task 9: UI — компонент ButtonGrid
- [ ] 9.1 Создать `src/components/ButtonGrid/ButtonGrid.tsx` и `ButtonGrid.module.css`
- [ ] 9.2 Реализовать 5-колоночную сетку с кнопкой «=» на 2 строки

## Task 10: UI — компонент HistoryPanel
- [ ] 10.1 Создать `src/components/HistoryPanel/HistoryPanel.tsx` и `HistoryPanel.module.css`
- [ ] 10.2 Реализовать: список записей, выбор записи, очистку, закрытие

## Task 11: UI — корневой компонент App
- [ ] 11.1 Создать `src/App.tsx` с `useReducer` и `useEffect` для клавиатуры
- [ ] 11.2 Реализовать маппинг клавиш (Property 20)
- [ ] 11.3 Применить стиль Windows Classic (titlebar, menubar, фиксированный размер 320×480)

## Task 12: Интеграционные тесты
- [ ] 12.1 Написать `src/__tests__/integration.test.ts` — полный цикл вычислений, localStorage, клавиатура

## Task 13: Финальная проверка
- [ ] 13.1 Запустить `npm run build` — убедиться в отсутствии ошибок TypeScript
- [ ] 13.2 Запустить `npm run test` — все тесты зелёные
- [ ] 13.3 Проверить визуальное соответствие Windows Classic в браузере
