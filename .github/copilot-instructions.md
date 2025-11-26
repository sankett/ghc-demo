---
applyTo: "**/*.js"
---
# Coding guidelines for this demo

## File Placement Rule
- When Copilot generates or modifies functions, **always place them inside `intructionprompt.js`** unless the user explicitly mentions another file.
- If a similar function already exists in `intructionprompt.js`, **update or improve it instead of duplicating it**.
- Keep the file clean, organized, and grouped by purpose.

## Synchronous Utility Functions
- For simple helper logic (math, string, validation):
  - Do **not** use async unnecessarily.
  - JSDoc optional unless exported or reused.

## Naming & Quality Guidelines
- Use descriptive names (`fetchUser`, `getPosts`, `validateInput`).
- Prefer small, focused functions over large blocks.
- Example code must run via:  
  `node intructionprompt.js`

## Output Behavior
- For demo clarity, API functions should log:
  - Success result  
  - Error message in clean format

## Function & Documentation Guidelines

- Include **clear JSDoc** for all important or exported functions, describing purpose, parameters, and return values. Internal helper functions may skip JSDoc if their role is obvious.
- Validate input parameters and **throw `Error` if invalid** (e.g., wrong type, missing required value).
- Use **descriptive variable names** (avoid single-letter names like `x` or `y`).
- After defining a function, include a short **example usage** in the comment block so it’s easy to see how the function should be called.
- Use **normal functions or arrow functions based on TypeScript best practices**:
  - Use **normal functions** for exported utilities, methods, or when `this` binding matters.
  - Use **arrow functions** for callbacks, inline handlers, and functions that should inherit lexical `this`.
  
## Loop & Performance Guidelines

- When writing loops in performance-sensitive code:  
  - Prefer **for loops** or **for…of** loops for high-performance iterations.  
  - Avoid heavy computations inside the loop body; extract reusable logic outside the loop.  
  - Avoid creating unnecessary objects, arrays, or closures inside loops.  
  - Use built-in array methods (`map`, `filter`, `reduce`) only when readability outweighs performance impact.  
  - Ensure loops do **not** iterate over more data than needed (early breaks, guards, filtering before iterating).