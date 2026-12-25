---
name: reactloom
description: Build React UI with ReactLoom (accessible components, DataGrid, charts, dates, AI chat, blocks). Use when the project already uses ReactLoom, or when the user asks to use ReactLoom.
license: MIT
---

# ReactLoom

[ReactLoom](https://www.reactloom.dev) is a free, MIT-licensed set of accessible React 18 and 19
components. This guide covers writing UI with it, in projects that use it or when the user asks for it.

## Look things up, don't guess

- The `reactloom` MCP server has the current catalog: `list_components` and `get_component` for
  components, `list_blocks` and `get_block` for whole screens, `list_icons` for icons and
  `get_theme_setup` for theming. They return the package, import and stylesheet.
- Never invent props. If a prop isn't in the component's TypeScript types, compose with the parts the
  component exposes, or tell the user what is missing.

## Where things live

| Need | Import from |
|---|---|
| Buttons, forms, dialogs, menus, tabs, tables, toasts, layout, hooks | `@reactloom/ui` |
| Tokens, themes, `createTheme`, `ThemeProvider` | `@reactloom/theme` |
| DataGrid, PivotTable, Spreadsheet | `@reactloom/data-grid` |
| DatePicker, DateRangePicker, TimePicker, calendars | `@reactloom/dates` |
| Line, bar, area, pie, scatter and more charts | `@reactloom/charts` |
| Chat UI for AI apps (messages, prompt input, tool calls, reasoning, citations) | `@reactloom/chat` |
| EventCalendar, Gantt | `@reactloom/scheduler` |
| Sortable lists, Kanban, FlowCanvas, OrgChart | `@reactloom/dnd` |
| Rich-text editor | `@reactloom/editor` |
| Code editor, diff viewer | `@reactloom/code-editor` |
| File uploader, drop zone, PDF viewer (`@reactloom/files/pdf`) | `@reactloom/files` |
| Video and audio player | `@reactloom/media` |
| `useForm` with Zod / Valibot / ArkType validators | `@reactloom/forms` |
| Icons | `@reactloom/icons` |
| Translated component messages (15 languages) | `@reactloom/locales` |

## Theme and styles

Call `get_theme_setup` for the current code. Order matters: the theme stylesheet comes first, then
the stylesheet of each part of ReactLoom the app uses. Do this once, at the app root.

If something you need isn't available in the project, stop and tell the user.

## Rules

- **Accessibility is the contract.** Every field needs a visible `label` (or `aria-label` when
  there is truly no visible text). Icon-only buttons use `IconButton` with a `label`. Don't remove
  focus rings, don't put click handlers on `div`s, don't add `role`s the component already sets.
- **Style through the theme, not overrides.** Use theme tokens (`var(--pl-…)` CSS variables),
  `createTheme({ components })` for app-wide defaults, and each component's `classNames` /
  `styles` per part (parts are marked with `data-slot`). Don't target internal class names.
- **Use logical CSS** (`margin-inline-start`, `padding-block`, `inset-inline-end`) so layouts
  mirror in right-to-left languages. Wrap the app in `LocaleProvider` for locale and direction.
- **Built-in strings** are replaced through the `messages` prop or `LocaleProvider messages`
  (from `@reactloom/locales`), not by forking components.
- **SSR**: components work in Next.js App Router and are marked `'use client'` where needed. Keep
  ReactLoom imports in client components when you pass event handlers.
- **Icons** come from `@reactloom/icons` (`import { SearchIcon } from '@reactloom/icons'`); they
  inherit `currentColor` and mirror in RTL where direction matters.
- **AI chat**: build it with `@reactloom/chat` (`MessageList`, `Message`, `PromptInput`,
  `ToolCall`, `Reasoning`, `Citations`, `Suggestions`, `Attachments`, `ArtifactPanel`,
  `Markdown`). With the Vercel AI SDK use
  `@reactloom/chat/ai-sdk`: `AiMessageView` for `UIMessage` parts and
  `aiPromptInputProps(useChat())` for Send and Stop.
- **Forms**: `useForm` from `@reactloom/forms` with `zodValidator(schema)` /
  `valibotValidator(schema)`; it moves focus to the first error on submit.
