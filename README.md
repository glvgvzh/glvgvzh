## Проекты

### [Cozy Kanban](https://github.com/glvgvzh/cozy-kanban) · [Открыть демо](https://cozy-kanban.vercel.app/)

Канбан-доска на React и TypeScript с офлайн-режимом. На компьютере задачи можно перетаскивать между колонками, на телефоне - переключать колонки свайпами. В демо задачи хранятся в браузере.

Как доска обновляет сроки в полночь и при возврате во вкладку - [хук useCurrentDay](https://github.com/glvgvzh/cozy-kanban/blob/main/src/hooks/useCurrentDay.ts) и [тесты с управляемым временем](https://github.com/glvgvzh/cozy-kanban/blob/main/src/hooks/useCurrentDay.test.ts).

### [Relay Desk](https://github.com/glvgvzh/relay-desk) · React Router, Vitest, Testing Library

Учебное приложение для работы с заявками. Мои доработки в существующем проекте - [предупреждение при уходе с изменённой формы](https://github.com/glvgvzh/relay-desk/pull/38) и [сброс фильтров очереди с очисткой URL](https://github.com/glvgvzh/relay-desk/pull/44). В обоих PR есть тесты пользовательских сценариев.

### [WhyNot](https://github.com/glvgvzh/why-not) · React Native, Expo, Jest

Мобильное приложение с мини-квестами. Задание можно заменить один раз в день. [Реализация и тесты](https://github.com/glvgvzh/why-not/pull/94) показывают, как лимит сохраняется после перезапуска и обновляется на следующий день.

## Изменения в коде

- [Pantry Pilot · Синхронизация](https://github.com/glvgvzh/bug-sandbox/pull/26) - защита от устаревших ответов API и три регрессионных теста.
- [Пульс города · Доступность](https://github.com/glvgvzh/bug-sandbox-2/pull/41) - общий хук для управления фокусом и обработки Tab и Escape в диалоге и боковой панели.
