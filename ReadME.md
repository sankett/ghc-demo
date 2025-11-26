# Topic : Custom Instructions

## Step 1
Task:
- Open regularprompt.js
- Prompt: "create a function to add two numbers"
- Result: Function is created in regularprompt.js

## Step 2
Task:
- Enable Preferences -> Settings -> Use Instruction Files
- Show .github\copilot-instructions.md
- open intructionprompt.js
- Prompt: "create a function to add two numbers"
- Copilot Chat: Show User reference ".github\copilot-instructions.md"
- Result: intructionprompt.js
- Show Difference: Open  regularprompt.js and intructionprompt.js

## Step 3
Task
- Copilot Chat: enter /Clear
- Top right of Copilot Chat Click "Show Chats.."
- Delete previous chat
- Disable Preferences -> Settings -> Use Instruction Files
- Repeat Step 1
- Prompt: "Create a function to generate fibonacci series for first n numbers where n is input to a function"

## Step 4
Task
- Copilot Chat: enter /Clear
- Top right of Copilot Chat Click "Show Chats.."
- Delete previous chat
- Repeat  Step 2 for Prompt: "Create a function to generate fibonacci series for first n numbers where n is input to a function"
- Result: intructionprompt.js
- Show Difference: Open  regularprompt.js and intructionprompt.js

# Topic : Custom Prompts
## Step 1
Task
- Copilot Chat: enter /Clear
- Top right of Copilot Chat Click "Show Chats.."
- Delete previous chat
- Show file add-js-function.prompt and explain
- Click View -> Comman Palette -> Chat: Run Prompt
- Select add-js-function
- Provide filePath= ./validators.js , functionName=validateEmail and description= this will validate email format
- Open validators.js and see result
- Provide filePath= ./validators.js , functionName=validatePhone and description= this will validate phone format for USA
- Open validators.js and see result

## Step 2
Task
- Show file create-api-function.prompt and explain
- Click View -> Comman Palette -> Chat: Run Prompt
- Select create-api-function
-  Provide filePath= ./ManageAPI.js , functionName=fetchProductData, apiUrl=https://fakestoreapi.com/products and httpMethod = GET
- Open manageapi.js and see result