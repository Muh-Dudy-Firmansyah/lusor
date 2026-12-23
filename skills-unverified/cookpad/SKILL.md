---
name: cookpad
description: Search and read recipes in the Cookpad app on Android. Use when the task involves finding recipes by dish or ingredients, opening a recipe to read ingredients and cooking steps, or checking saved recipe collections.
keywords:
  - cookpad
  - recipe
  - recipes
  - ingredients
  - cooking
  - search
  - saved
platform:
  - android
app_package: com.mufumbo.android.recipe.search
---

# Cookpad

## Opening and moving around
- Start with read-only discovery via `lusor-ai scrape app://com.mufumbo.android.recipe.search --formats markdown` (verified: `screensRead: 8`, `reachedEnd: true` on home/trending).
- Pick navigation tabs and actions by label, not screen position. Note Compose surfaces (`ComposeView`, `myMealPlanFabComposeView`) and bottom tabs (`Search`, `Plan`, `Your Collection`).

## Searching
1. Capture a fresh snapshot and tap the search entry via `interact --code` (`page.snapshot()` + `page.tap()`, e.g. `e63`, `seq: 11`) to reach the search screen (`seq: 12`: `Search users`, `Back`, `Search`, `Type ingredients…`, `Open recipe filter`).
2. Watch for `usersearch` sub-state transitions after tapping search.
3. Entering dish names/ingredients and opening recipe cards are not yet verified end-to-end in this draft.

## Reading a recipe (unverified)
- Check the recipe title, ingredients list, and numbered steps before summarizing.
- Do not invent measurements or substitutions not shown on screen.

## Traps and CLI limitations (`lusor-ai@0.2.5`)
- Separate `--direct` `state` + `tap` calls can increment `seq` between turns and trigger `StaleRefError`.
- `page.type` is not supported in `interact --code` (`page.type is not supported in interact code yet`).
- `--stop` only accepts `--id` (and optional `--artifacts`), not `--device`.

## Login, publish, or subscribe
- Hand off any login or account sign-in session to the user per Lusor SOP; never bypass login prompts, CAPTCHAs, or verification checks.
- Never post a recipe, upload a Cooksnap, send messages, post comments, or start a paid subscription unless explicitly asked.

## Interruptions
- Permission or notification prompts: handle only what the task needs, or stop and ask if account sign-in is required.
