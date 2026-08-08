# @nan0web/payloadcms-keyboard-accessibility

Payload CMS Admin plugin for predictable keyboard navigation in forms and modal dialogs.

## Documentation

- [English documentation](docs/en/README.md)
- [Українська документація](docs/uk/README.md)

## Install

```bash
pnpm add @nan0web/payloadcms-keyboard-accessibility
```

## Links

- [GitHub](https://github.com/nan0web/payloadcms-keyboard-accessibility)
- [npm](https://www.npmjs.com/package/@nan0web/payloadcms-keyboard-accessibility)

## Встановлення

Після публікації пакета встановіть його у Payload application:

```bash
npm install @nan0web/payloadcms-keyboard-accessibility
```

## Підключення

Додайте плагін до конфігурації Payload без змін у колекціях:

```js
import { buildConfig } from 'payload'
import { payloadKeyboardFocus } from '@nan0web/payloadcms-keyboard-accessibility'

export default buildConfig({
  plugins: [payloadKeyboardFocus()],
})
```

Плагін підтримує опції для налаштування scope, selectors та opt-out-поведінки:

```js
plugins: [
  payloadKeyboardFocus({
    fieldSelector: 'input, textarea, select, [contenteditable="true"]',
    submitSelector: 'button[type="submit"], button',
    scopeSelector: 'form, [role="dialog"]',
    optOutAttribute: 'data-keyboard-focus-ignore',
  }),
],
```

## Перевірка у `../testing-app`

Для Payload application використовуйте tarball, а не `file:` symlink. Symlink може спричинити рекурсивне сканування Turbopack.

Створіть tarball пакета:

```bash
cd /Users/i/src/apps/payload-keyboard-focus
pnpm pack --pack-destination /tmp
```

Підключіть tarball до `testing-app`:

```bash
cd /Users/i/src/apps/testing-app
pnpm add /tmp/nan0web-payloadcms-keyboard-accessibility-0.1.0.tgz
```

Додайте плагін у `src/plugins/index.ts`:

```ts
import { payloadKeyboardFocus } from '@nan0web/payloadcms-keyboard-accessibility'

export const plugins: Plugin[] = [
  payloadKeyboardFocus(),
  // інші плагіни
]
```

Після зміни Payload Admin config перегенеруйте import map і запустіть application:

```bash
pnpm generate:importmap
pnpm dev
```

Відкрийте `http://localhost:3000/admin` та перевірте focus першого доступного поля, `Cmd+Enter`/`Ctrl+Enter`, modal relation/upload dialog і textarea/rich-text.

Після змін у пакеті повторіть пакування та встановлення tarball:

```bash
cd /Users/i/src/apps/payload-keyboard-focus
pnpm pack --pack-destination /tmp

cd /Users/i/src/apps/testing-app
pnpm add /tmp/nan0web-payloadcms-keyboard-accessibility-0.1.0.tgz
pnpm generate:importmap
```

Якщо Turbopack використовує старий кеш, очистіть його перед повторним запуском:

```bash
rm -rf /Users/i/src/apps/testing-app/.next
```

## Поведінка клавіатури

- Звичайний `Enter` не виконує submit форми.
- `Cmd+Enter` або `Ctrl+Enter` шукає primary submit action у поточній формі чи діалозі та запускає її.
- Shortcut запускає submit форми навіть із поля багаторядкового або rich-text контенту; звичайний `Enter` не перехоплюється.
- Фокус обмежується поточним scope, тому поле за межами відкритого діалогу не вибирається.

## Ручна перевірка

У Payload application:

1. Відкрийте `/admin`.
2. Перейдіть до колекції з формою.
3. Переконайтеся, що перше видиме та доступне поле отримало фокус.
4. Змініть значення і натисніть `Cmd+Enter` на macOS або `Ctrl+Enter` на Windows/Linux.
5. Відкрийте modal relation/upload dialog і повторіть перевірку фокусу та submit.
6. У `textarea` або rich-text редакторі переконайтеся, що `Cmd/Ctrl+Enter` виконує submit, а звичайний `Enter` не перехоплюється.

## Перевірка тестами

```bash
npm run release:spec
npm test
npm run test:e2e -- --grep keyboard-focus
```

Unit/contract-тести та Payload Playwright E2E-тести мають запускатися незалежно.

## Межі функціональності

Плагін не призначений для:

- заміни Payload Admin UI або зміни його стилів;
- автоматичної зміни Tab order;
- submit через звичайний `Enter`;
- submit через звичайний `Enter` у `textarea` або rich-text/editor;
- внесення змін у `payload-self-storage`.
