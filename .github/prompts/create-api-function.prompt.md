---
agent: agent
name: create-api-function
description:  Create or update a JavaScript function in  specific file to call an external HTTP API.
---
Your goal is to create a JavaScript function in `${input:filePath}`  that calls an external HTTP API and follows the project’s coding standards.

**How to use this prompt:**
1. Open the file `${input:filePath}` in the current workspace. and review the instructions.
2. If the file does not exist, create it.
3. Run this prompt using your Copilot or automation tool.
4. The agent must automatically generate and insert the function into `${input:filePath}` in the current repository.
5. Create or update a function named `${input:functionName}` with the following behavior:

**Automation requirement:**  
When this prompt is run, the agent must directly update `${input:filePath}` and add the function below (do not just return code in chat)

Requirements for the function:

* Use the Fetch API to make an HTTP request to `${input:apiUrl}` with the specified method `${input:httpMethod}`.
* Accept parameters for URL, request options (headers, body, etc.), and any other necessary inputs.
* Handle HTTP response statuses:
  * For 2xx responses, parse and return the JSON response.
  * For non-2xx responses, throw an Error with a message including the status code and status text.
* Use async/await (do not use .then() chains or raw new Promise unless absolutely necessary).
* Validate input parameters (e.g., URL, options) and throw Error if invalid.
* Return a structured object, e.g.:
  * { success: true, data } on success
  * { success: false, error } on failure
* Include clear JSDoc for exported or important functions:
  * Purpose
  * Parameters (with types and descriptions)
  * Return type and shape
  * Error behavior
* Use descriptive variable names (avoid single-letter names like x, y).
* After defining the function, include a short example usage in the JSDoc @example block, runnable with:
  node `${input:filePath}`