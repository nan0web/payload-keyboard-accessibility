# @nan0web/payloadcms-keyboard-accessibility

Payload CMS Admin plugin for predictable keyboard navigation in forms and modal dialogs.

## Features

- Focuses the first visible and enabled field when a form or dialog opens.
- Supports `Cmd+Enter` on macOS and `Ctrl+Enter` on Windows/Linux for the primary save action.
- Works in regular forms and modal dialogs.
- Does not steal an existing user focus during re-renders.
- Skips hidden, disabled, and opted-out fields.
- Supports fields including `textarea` and `contenteditable` without intercepting ordinary `Enter`.
- Safely handles forms without a submit button.

The plugin does not change Payload backend behavior, schemas, collections, or storage adapters.

## Installation

```bash
pnpm add @nan0web/payloadcms-keyboard-accessibility
```

## Configuration

```js
import { buildConfig } from 'payload'
import { payloadKeyboardFocus } from '@nan0web/payloadcms-keyboard-accessibility'

export default buildConfig({
  plugins: [payloadKeyboardFocus()],
})
```

Options can customize the field, submit, scope, and opt-out selectors:

```js
payloadKeyboardFocus({
  fieldSelector: 'input, textarea, select, [contenteditable="true"]',
  submitSelector: 'button[type="submit"], button',
  scopeSelector: 'form, [role="dialog"]',
  optOutAttribute: 'data-keyboard-focus-ignore',
})
```

## Keyboard behavior

- Ordinary `Enter` is not intercepted.
- `Cmd+Enter` or `Ctrl+Enter` triggers the primary submit action in the current form or dialog.
- The shortcut works from textareas and rich-text/contenteditable fields.
- Focus is limited to the current form or dialog scope.

## Development checks

```bash
pnpm test
pnpm test:all
```

## License

ISC
