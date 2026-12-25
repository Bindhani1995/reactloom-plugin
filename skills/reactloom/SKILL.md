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
  `get_theme_setup` for theming. They return the import and stylesheet.
- Never invent props. If a prop isn't in the component's TypeScript types, compose with the parts the
  component exposes, or tell the user what is missing.

## What ReactLoom covers

- Buttons, forms, dialogs, menus, tabs, tables, toasts, layout and hooks
- Data grids, pivot tables and spreadsheets
- Date and time pickers, event calendars and Gantt charts
- Line, bar, area, pie, scatter and more charts
- Chat screens for AI apps: messages, prompt input, tool calls, reasoning and citations
- Sortable lists, Kanban boards, flow diagrams and org charts
- Rich-text and code editors, file uploads, PDF viewing, video and audio players
- Icons, themes and translated messages in 15 languages

`get_component` returns the exact import for each one, and `get_theme_setup` returns the theme code.
If something isn't available in the project, stop and tell the user.

## Rules

- **Accessibility is the contract.** Every field needs a visible `label` (or `aria-label` when
  there is truly no visible text). Icon-only buttons use `IconButton` with a `label`. Don't remove
  focus rings, don't put click handlers on `div`s, don't repeat a `role` the component already sets.
- **Style through the theme, not overrides.** Use theme tokens (`var(--pl-…)` CSS variables),
  `createTheme({ components })` for app-wide defaults, and each component's `classNames` /
  `styles` per part (parts are marked with `data-slot`). Don't target internal class names.
- **Use logical CSS** (`margin-inline-start`, `padding-block`, `inset-inline-end`) so layouts
  mirror in right-to-left languages. Wrap the app in `LocaleProvider` for locale and direction.
- **Built-in strings** are replaced through the `messages` prop or `LocaleProvider messages`,
  not by forking components.
- **SSR**: components work in Next.js App Router and are marked `'use client'` where needed. Keep
  ReactLoom imports in client components when you pass event handlers.
- **Icons**: find them with `list_icons`. They inherit `currentColor` and mirror in RTL where direction matters.
- **AI chat**: build it with the chat components (`MessageList`, `Message`, `PromptInput`,
  `ToolCall`, `Reasoning`, `Citations`, `Suggestions`, `Attachments`, `ArtifactPanel`,
  `Markdown`). With the Vercel AI SDK use
  `AiMessageView` for `UIMessage` parts and
  `aiPromptInputProps(useChat())` for Send and Stop.
- **Forms**: `useForm` with `zodValidator(schema)` /
  `valibotValidator(schema)`; it moves focus to the first error on submit.
