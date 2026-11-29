# PromptVault Pro

A single-page, ad-ready AI prompt library. **114 tested prompts** across 6 categories.

## Features

- 🔍 Real-time search + category + model filter
- 📌 Save/bookmark prompts (localStorage)
- 🎯 Pagination (9 per page)
- ✏️ Customize variables in-modal
- 📋 One-click clipboard copy
- 🌙 Responsive, mobile menu
- ♿ WCAG-friendly (focus trap, aria-live)
- 🔒 XSS-escaped user submissions
- 📝 User-submitted prompts persist via localStorage

## How to add a new prompt

**Step 1:** Open the relevant file in `prompts/`
**Step 2:** Add a comma after the last `}` and paste a new object:

```js
{id:115,title:"My New Prompt",category:"Business & Finance",model:"Claude 3.7 Sonnet",description:"One-line description.",prompt:"Act as [Role]. Do [Task] with [Variable]."},
