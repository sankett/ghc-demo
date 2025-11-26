---
agent: agent
name: add-js-function
description: Create or update a JavaScript function in a specific file.
---

You are an expert JavaScript engineer working in a modern frontend codebase.

Task:
1. Open the file `${input:filePath}` in the current workspace.
2. If the file does not exist, create it as a JavaScript module.
3. Create or update a function named `${input:functionName}` with the following behavior:
   - It is declared using a named `export function ${input:functionName}(...args) {}` form.
   - It uses modern JavaScript (ES2015+).
   - It has a clear JSDoc comment describing parameters and return value.
4. If a function with that name already exists in the file:
   - Refactor the existing implementation to match the new behavior and style.
   - Do not create a duplicate function.
5. Keep existing imports, exports, and other code in the file intact.
6. After making the changes, show me:
   - The updated contents of `${input:filePath}`.
   - A brief, bullet-point summary of what you changed.

Ask me for:
- `filePath` (for example: `src/utils/validators.js`)
- `functionName` (for example: `validatePhoneNumber`)
- And a one-line description of what the function should do, then implement it accordingly.