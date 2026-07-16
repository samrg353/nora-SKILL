---
name: nora-automation
description: '**AUTOMATION SKILL** — Create, modify, and manage NORA desktop automation workflows, scripts, and schedules. USE FOR: building node-based automation workflows; creating workflow config files (.js); generating organized Python/Node.js scripts for automation tasks; setting up cron schedules; configuring edge routing between nodes; handling condition logic and AI agent workflows; organizing scripts in dedicated directories. INVOKES: file creation tools for workflows and scripts, directory organization, cron expression generation. DO NOT USE FOR: runtime debugging (use NORA UI); general coding questions unrelated to NORA; VS Code extension development. FOR QUICK TASKS: For simple script edits or single workflow modifications, edit directly without loading this skill.'
---

# NORA Automation Skill

## Overview

NORA (Node Orchestration & Runtime Automation) is a desktop automation platform that uses visual node-based workflows to orchestrate scripts, commands, and AI agents. This skill helps you create, modify, and manage NORA workflows, scripts, and schedules.

**Key Capabilities:**
- Create workflow config files (`.js` ESM or CJS format)
- Generate organized automation scripts (Python, Node.js, PowerShell, Bash)
- Guide schedule setup through NORA's Scheduler UI
- Handle complex edge routing with proper labels and sourceHandles
- Set up AI agent workflows with custom tools and Tool Library references
- Organize scripts in dedicated directory structures
- Validate routing configuration against node-type rules

## Workflow Config File Structure

### Basic Template (ESM Format - Recommended)

```javascript
export const workflowBlocks = [
  {
    "id": "unique-node-id",
    "type": "script",  // or: condition, wait, aiAgent, aiAutonomousAgent, aiAgentNative, etc.
    "title": "Display Name",
    "description": "What this node does",
    "command": "python script.py",
    "workingDir": "C:/path/to/project",
    "position": { "x": 100, "y": 300 }
  }
];

export const workflowConnections = [
  {
    "id": "edge-1",
    "source": "source-node-id",
    "target": "target-node-id",
    "type": "smoothstep"
  }
];
```

### CJS Format (Also Supported)

```javascript
module.exports = {
  workflowBlocks: [ /* ... */ ],
  workflowConnections: [ /* ... */ ]
};
```

## Node Types Reference

### 1. Command Node (type: "script")

Executes shell commands, scripts, or system processes.

> **📌 RULE: Always include a `links` field on every `script` node** pointing to the script file being executed. This gives one-click access to open the script directly from the NORA canvas.
>
> ```javascript
> "links": [
>   { "label": "Open Script", "url": "file:///C:/Users/Sam G/Documents/NORA/automation/scripts/category/script_name.py" }
> ]
> ```
> You may include additional links (e.g., output folder, docs) alongside the script link.

**Example:**
```javascript
{
  "id": "step-1",
  "type": "script",
  "title": "Run Data Processing",
  "description": "Process incoming CSV files",
  "command": "python scripts/process_data.py --input data/incoming",
  "workingDir": "C:/Users/Sam G/Documents/NORA/automation/project",
  "interactive": false,
  "links": [
    { "label": "Open Script", "url": "file:///C:/Users/Sam G/Documents/NORA/automation/project/scripts/process_data.py" },
    { "label": "Output Folder", "url": "file:///C:/Users/Sam G/Documents/NORA/automation/output" }
  ],
  "position": { "x": 100, "y": 300 }
}
```

> **⚠️ PATHS WITH SPACES: Always quote script paths in `command` and `args` fields.**
> If the working directory or script path contains a space (e.g. `C:/Users/My Name/...`), the shell splits at the space and the script receives a garbled path.
>
> ```javascript
> // WRONG — breaks if path contains a space
> "command": "python C:/path/with spaces/scripts/foo.py"
>
> // CORRECT
> "command": "python \"C:/path/with spaces/scripts/foo.py\""
>
> // CORRECT (args field on custom tools)
> "args": "\"C:/path/with spaces/scripts/foo.py\" {filename}"
> ```
> This applies to every `script` node `command`, every agent tool `args` field, and any `customScriptAgent` where the path contains a space.

**All Fields:**

| Field | Required | Description | Default |
|-------|----------|-------------|---------|
| `id` | ✅ | Unique node identifier | — |
| `type` | ✅ | Must be `"script"` | — |
| `title` | ✅ | Display name on canvas | — |
| `description` | ❌ | Short description text | `""` |
| `command` | ✅ | Shell command to execute | — |
| `workingDir` | ❌ | Directory to run command in | `.` |
| `interactive` | ❌ | Show terminal input field | `false` |
| `links` | ❌ | Array of `{label, url}` objects for quick-access buttons | `[]` |
| `retryEnabled` | ❌ | Enable automatic retries on failure | `false` |
| `retryAttempts` | ❌ | Max retry attempts (1-10) | `3` |
| `retryDelayMs` | ❌ | Initial delay between retries in ms | `1000` |
| `retryBackoff` | ❌ | `"fixed"`, `"linear"`, or `"exponential"` | `"fixed"` |
| `timeout` | ❌ | Hard timeout in ms (0 = no limit) | `0` |
| `position` | ✅ | `{ x, y }` canvas coordinates | — |

### 2. Condition Node (type: "condition")

Routes workflow based on logic evaluation.

> **⚠️ CRITICAL: NEVER use `logicType: "status"` for routing decisions.**
> `"status"` checks the parent node's exit code. A non-zero exit causes NORA to display **"Command failed"** on the node — terrible UX that makes it look broken even when the script ran correctly.
>
> **ALWAYS prefer `"output-contains"` or `"output-matches"`.** Have your script **always exit 0** and print a keyword (e.g. `SERVER_UP` / `SERVER_DOWN`, `READY` / `NOT_READY`), then match on that keyword. This way the node always shows as succeeded and the condition routes cleanly.
>
> Only use `"status"` if a genuine crash (unhandled exception) is the thing you're detecting — and even then, prefer wrapping in try/except and printing a keyword instead.

**Recommended Pattern — output-contains:**
```javascript
// Condition node
{
  "id": "check-result",
  "type": "condition",
  "title": "Check Status",
  "description": "Route based on keyword in previous node's output",
  "logicType": "output-contains",
  "searchString": "READY",
  "position": { "x": 450, "y": 300 }
}
// Edges: label "contains" → success path, label "not-contains" → failure path
```

```python
# Script feeding the condition — ALWAYS exit 0, print a keyword
print("READY")    # or print("NOT_READY")
sys.exit(0)        # ALWAYS 0
```

**All Fields:**

| Field | Required | Description | Default |
|-------|----------|-------------|---------|
| `id` | ✅ | Unique node identifier | — |
| `type` | ✅ | Must be `"condition"` | — |
| `title` | ✅ | Display name on canvas | — |
| `description` | ❌ | Short description text | `""` |
| `logicType` | ✅ | Logic type (see table below) | — |
| `searchString` | ❌ | For `output-contains`: text to search for | `""` |
| `caseSensitive` | ❌ | For `output-contains`: case-sensitive match | `false` |
| `regexPattern` | ❌ | For `output-matches`: regex pattern | `""` |
| `regexFlags` | ❌ | For `output-matches`: regex flags | `"i"` |
| `threshold` | ❌ | For `numeric-threshold`: threshold value | `0` |
| `operator` | ❌ | For `numeric-threshold`: `">="`, `">"`, `"<="`, `"<"`, `"==="` | `">="` |
| `rangeMin` | ❌ | For `numeric-range`: minimum value | `0` |
| `rangeMax` | ❌ | For `numeric-range`: maximum value | `100` |
| `startTime` | ❌ | For `time-window`: start time `"HH:MM"` | `"09:00"` |
| `endTime` | ❌ | For `time-window`: end time `"HH:MM"` | `"17:00"` |
| `timezone` | ❌ | For `time-window`: timezone | `"local"` |
| `selectedDays` | ❌ | For `day-check`: array of day indices (0=Sun...6=Sat) | `[1,2,3,4,5]` |
| `expression` | ❌ | For `json-expression`: JS expression to evaluate | `""` |
| `variables` | ❌ | For `json-expression`: object of variables | `{}` |
| `position` | ✅ | `{ x, y }` canvas coordinates | — |

**Logic Types & Edge Labels:**

| logicType | Extra Fields Needed | Edge Labels |
|-----------|--------------------|--------------|
| `"status"` | (none — checks parent exit code) | `"success"`, `"error"` |
| `"output-check"` | (none — checks if output exists) | `"has-output"`, `"no-output"` |
| `"output-contains"` | `searchString`, `caseSensitive` (bool, default false) | `"contains"`, `"not-contains"` |
| `"output-matches"` | `regexPattern`, `regexFlags` (default `"i"`) | `"matches"`, `"no-match"` |
| `"numeric-threshold"` | `threshold` (number), `operator` (`">=" ">" "<=" "<" "==="`) | `"above"`, `"below"` |
| `"numeric-range"` | `rangeMin`, `rangeMax` | `"in-range"`, `"out-of-range"` |
| `"time-window"` | `startTime` (`"HH:MM"`), `endTime` (`"HH:MM"`), `timezone` (`"local"`) | `"in-window"`, `"out-of-window"` |
| `"day-check"` | `selectedDays` (array of 0-6 indices, e.g. `[1,2,3,4,5]`) | `"match"`, `"no-match"` |
| `"json-expression"` | `expression`, `variables` (object) | `"true"`, `"false"` |

### 3. Wait Node (type: "wait")

Pauses execution for a duration.

```javascript
{
  "id": "delay",
  "type": "wait",
  "title": "Wait 30 Seconds",
  "description": "Rate limiting delay",
  "duration": 30,
  "unit": "seconds",  // or "minutes" or "hours"
  "position": { "x": 450, "y": 300 }
}
```

**All Fields:**

| Field | Required | Description | Default |
|-------|----------|-------------|---------|
| `id` | ✅ | Unique node identifier | — |
| `type` | ✅ | Must be `"wait"` | — |
| `title` | ✅ | Display name on canvas | — |
| `description` | ❌ | Short description text | `""` |
| `duration` | ✅ | Number of time units to wait | — |
| `unit` | ❌ | `"seconds"`, `"minutes"`, or `"hours"` | `"seconds"` |

> **⚠️ `duration` is NOT milliseconds.** `duration: 3` with `unit: "seconds"` waits 3 seconds. `duration: 3000` would wait 3000 seconds (~50 minutes). The runner multiplies by 1000 internally — never put ms values here.
| `position` | ✅ | `{ x, y }` canvas coordinates | — |

### 3b. Wait Until Time Node (type: "wait-until-time")

Pauses workflow until a specific time of day. If the target time has already passed today, waits until that time tomorrow.

```javascript
{
  "id": "wait-for-morning",
  "type": "wait-until-time",
  "title": "Wait Until 9 AM",
  "description": "Gate: hold workflow until business hours",
  "targetTime": "09:00",
  "position": { "x": 450, "y": 300 }
}
```

**All Fields:**

| Field | Required | Description | Default |
|-------|----------|-------------|---------|
| `id` | ✅ | Unique node identifier | — |
| `type` | ✅ | Must be `"wait-until-time"` | — |
| `title` | ✅ | Display name on canvas | — |
| `description` | ❌ | Short description text | `""` |
| `targetTime` | ✅ | Target time in `"HH:MM"` format (24-hour) | — |
| `position` | ✅ | `{ x, y }` canvas coordinates | — |

### 4. AI Autonomous Agent (type: "aiAutonomousAgent")

Multi-step AI agent that iteratively executes tools.

```javascript
{
  "id": "ai-agent",
  "type": "aiAutonomousAgent",
  "title": "Data Quality Agent",
  "description": "Autonomous data validation and cleaning",
  "aiProvider": "anthropic",  // or "openai", "gemini"
  "aiModel": "claude-sonnet-4-20250514",
  "userRequest": "Analyze incoming data and run quality checks",
  "goalPrompt": "You are a data quality agent...",
  "memoryFolderPath": "C:/Users/Sam G/Documents/NORA/automation/temp",
  "filePattern": "*.txt;*.html",
  "sortBy": "modified",
  "maxIterations": 15,
  "timeoutMinutes": 30,
  "budgetLimit": 10.00,
  "tools": [
    {
      "name": "validate_schema",
      "description": "Validate data against schema",
      "command": "python",
      "args": "scripts/validate.py --file {file_path}",
      "workingDir": "C:/automation"
    }
  ],
  "position": { "x": 450, "y": 300 }
}
```

**All Fields:**

| Field | Required | Description | Default |
|-------|----------|-------------|---------|
| `id` | ✅ | Unique node identifier | — |
| `type` | ✅ | Must be `"aiAutonomousAgent"` | — |
| `title` | ✅ | Display name on canvas | — |
| `description` | ❌ | Short description text | `""` |
| `aiProvider` | ❌ | `"gemini"`, `"openai"`, or `"anthropic"` | `"gemini"` |
| `aiModel` | ❌ | Model identifier (or `"custom"` for custom model) | Provider default |
| `aiModelCustom` | ❌ | Custom model ID when `aiModel: "custom"` | `""` |
| `userRequest` | ✅ | Task/objective description | `""` |
| `goalPrompt` | ❌ | System prompt defining agent behavior | `""` |
| `memoryFolderPath` | ❌ | Folder of context files | `""` |
| `filePattern` | ❌ | Semicolon-separated file globs | `"*.txt;*.html"` |
| `sortBy` | ❌ | `"modified"` or `"created"` | `"modified"` |
| `maxMemoryFiles` | ❌ | Max files to load from memory folder | `5` |
| `maxIterations` | ❌ | Max tool-call cycles | `10` |
| `timeoutMinutes` | ❌ | Overall timeout in minutes | `30` |
| `budgetLimit` | ❌ | Max AI cost in USD | `10` |
| `maxTokens` | ❌ | Max output tokens per response | `16384` |
| `tools` | ❌ | Tool definitions — `toolRef` objects or inline | `[]` |
| `allowToolDiscovery` | ❌ | Allow agent to discover tools dynamically | `false` |
| `debugMode` | ❌ | Show debug info on node | `false` |
| `position` | ✅ | `{ x, y }` canvas coordinates | — |

> **Note:** Some older bundled example workflows still use `inlineTools`. The current correct field name is `tools`.

**Tool Definition Formats:**
```javascript
// Inline tool definition
{ "name": "my_tool", "description": "...", "command": "python", "args": "script.py", "workingDir": "..." }

// Built-in tool by name
{ "name": "write_file" }

// Tool Library reference (installed tool)
{ "toolRef": { "toolId": "my-org/my-tool", "version": "1.0.0" } }
```

**Tool Script Interface (`--config` protocol):**

When NORA calls a custom tool script, it always passes a single `--config` flag pointing to a temp JSON file containing all parameters:

```
python my_tool.py --config "C:\Users\Sam G\.nora\tools\<toolId>\<version>\.workflow-temp\tool_<Name>_<id>.json"
```

Your tool script **must** read and parse that file. The JSON contains the parameter keys defined in the tool's config template:

```python
import json, sys, argparse

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--config", required=True, help="Path to NORA params JSON")
    args = parser.parse_args()

    with open(args.config, "r", encoding="utf-8") as f:
        params = json.load(f)

    input_dir  = params["input_dir"]   # keys match your tool config
    output_dir = params["output_dir"]
    # ... your logic ...

if __name__ == "__main__":
    main()
```

**Debug re-runs:** NORA preserves the temp config file on failure and logs the exact command to reproduce it manually:
```
To reproduce manually:
  cd "C:/Users/Sam G/.nora/tools/<toolId>/<version>" && python -X utf8 files/my_tool.py --config ".../.workflow-temp/tool_<Name>_<id>.json"
```
Use that command as-is — no need for a positional-args fallback.

**Output Handles:** `"complete"`, `"partial"`, `"needs-input"`, `"error"`


### 4b. AI Agent Native (type: "aiAgentNative")

Autonomous multi-step agent that uses the provider's **native tool-calling API** instead of JSON-in-prompt parsing.

```javascript
{
  "id": "native-agent",
  "type": "aiAgentNative",
  "title": "AI Agent Native",
  "description": "Native tool-calling autonomous agent",
  "aiProvider": "anthropic",  // or "openai", "gemini"
  "aiModel": "claude-sonnet-4-6",
  "userRequest": "Process the queue and write a report",
  "goalPrompt": "Use tools to complete the task and save outputs",
  "memoryFolderPath": "C:/Users/Sam G/Documents/NORA/automation/context",
  "filePattern": "*.txt;*.md;*.json",
  "sortBy": "modified",
  "maxMemoryFiles": 5,
  "maxIterations": 10,
  "timeoutMinutes": 30,
  "budgetLimit": 10,
  "maxTokens": 128000,
  "tools": [
    { "name": "write_file" }
  ],
  "allowToolDiscovery": false,
  "position": { "x": 450, "y": 300 }
}
```

**All Fields:**

| Field | Required | Description | Default |
|-------|----------|-------------|---------|
| `id` | ✅ | Unique node identifier | — |
| `type` | ✅ | Must be `"aiAgentNative"` | — |
| `title` | ✅ | Display name on canvas | — |
| `description` | ❌ | Short description text | `""` |
| `aiProvider` | ❌ | `"anthropic"`, `"openai"`, or `"gemini"` | `"anthropic"` |
| `aiModel` | ❌ | Model identifier (or `"custom"` for custom model) | Provider default |
| `aiModelCustom` | ❌ | Custom model ID when `aiModel: "custom"` | `""` |
| `userRequest` | ❌ | Task/objective description | `""` |
| `goalPrompt` | ❌ | System prompt defining agent behavior | `""` |
| `memoryFolderPath` | ❌ | Folder of context files | `""` |
| `filePattern` | ❌ | Semicolon-separated file globs | `"*.txt;*.md;*.json"` |
| `sortBy` | ❌ | `"modified"` or `"created"` | `"modified"` |
| `maxMemoryFiles` | ❌ | Max files to load from memory folder | `5` |
| `maxIterations` | ❌ | Max tool-call cycles | `10` |
| `timeoutMinutes` | ❌ | Overall timeout in minutes | `30` |
| `budgetLimit` | ❌ | Max AI cost in USD | `10` |
| `maxTokens` | ❌ | Max output tokens per response | `128000` |
| `tools` | ❌ | Tool definitions — `toolRef` objects, built-ins, or inline tools | `[]` |
| `allowToolDiscovery` | ❌ | Allow agent to discover tools dynamically | `false` |
| `defaultWorkingDir` | ❌ | Default directory for tool operations. **Set this explicitly** — without it the agent falls back to `~/Documents/NORA/aa-workdir` and may `list_directory` that folder on the first iteration, getting confused by unrelated files. | `""` |
| `debugMode` | ❌ | Show debug info on node | `false` |
| `position` | ✅ | `{ x, y }` canvas coordinates | — |

**Output Handles:** `"complete"`, `"partial"`, `"error"`

> **Note:** `aiAgentNative` can surface a `needs_input` UI state during interactive runs, but workflow routing still uses only `complete`, `partial`, and `error` handles.

> **⚠️ CRITICAL — How `aiAgentNative` actually works (different from `aiAutonomousAgent`):**
>
> 1. **Native tool calling — not JSON-in-prompt.** The model communicates via the provider's structured function-call API (OpenAI function calling / Anthropic tools API). `isComplete` fires only when the model returns `finish_reason: stop` with no pending tool calls. You **cannot** instruct the model to "just answer in text/JSON" — the loop is driven by tool calls, not freeform responses.
>
> 2. **Built-in tools are always injected.** `read_file`, `write_file`, `list_directory`, `file_exists`, `run_command` are always available regardless of what is in the `tools` field. The `tools` field only adds user-defined tools on top of these builtins.
>
> 3. **System prompt hardcodes tool-use enforcement.** The runner injects: *"Do NOT write content directly in your response — always use the appropriate tool."* Any `goalPrompt` that says "just answer as text" or "respond with JSON" will be overridden. The agent **must** call at least one tool to complete — a text-only response will not fire the `complete` handle.
>
> 4. **`upstreamContext` is injected into the system prompt.** The model cannot cleanly distinguish upstream context from the rest of the system prompt. Do not ask the agent to copy upstream context verbatim — give it a concrete task that *uses* the upstream context.
>
> 5. **Always set `defaultWorkingDir`.** Without it the agent defaults to `~/Documents/NORA/aa-workdir`. On the first iteration it typically calls `list_directory` on that folder and gets confused by unrelated files from other runs. Point it at your project folder explicitly.


> **⚠️ CRITICAL: `memoryFolderPath` is READ-ONLY. It does NOT control where outputs are written.**
>
> This rule applies to **both** `aiAutonomousAgent` and `customScriptAgent`.
>
> `memoryFolderPath` only loads context files INTO the node at startup. It does **not** decide where output files go.
>
> - For **AI Autonomous Agent**: it does not control where `core/write-file` writes.
> - For **Custom Script Agent**: it does not control where your Python/Node script writes files.
>
> If you use a relative output path, the file may land in an internal work directory or another unexpected runtime location — **not** the session folder, memory folder, or project folder you intended.
>
> **RULE: Every output file path must be an explicit full absolute path.**
>
> ```javascript
> // ✗ WRONG — relative path, destination is ambiguous
> "goalPrompt": "...save output to: report.md"
> "goalPrompt": "...save output to the session folder: report.md"
> "userRequest": "Write results to report.md"
>
> // ✓ CORRECT — output path is explicit and predictable
> "goalPrompt": "...save output using the full absolute path:\nC:/Users/Sam G/Documents/NORA/automation/data/seo_sessions/current/report.md"
> "userRequest": "Write results to C:/Users/Sam G/Documents/NORA/automation/data/seo_sessions/current/report.md"
> ```
>
> **AI Autonomous Agent rule:** if the workflow expects a file to be created via `core/write-file`, explicitly require the tool call in the `goalPrompt`.
>
> ```
> CRITICAL: You MUST call write_file to save your output before finishing.
> Do not summarise and stop — actually call the write_file tool.
> A run that does not produce a saved file has FAILED.
> ```
>
> **Custom Script Agent rule:** if the script writes files directly with Python or Node file I/O, the script must also use a full absolute path. Do **not** assume `memoryFolderPath`, `workingDir`, or a relative filename will place the file in the intended folder.
>
> Combine both rules: require explicit file creation behavior and always specify the final output path as a full absolute path.


### 5. Custom Script Agent (type: "customScriptAgent")

**What It Is:** Your own Python or Node.js script that NORA runs as a subprocess. Communicates with NORA via JSON over stdin/stdout. You control ALL the logic - it's not inherently "AI" unless you make it call AI APIs.

**Use Cases:**
- Custom routing logic based on file analysis
- Call AI APIs (OpenAI, Anthropic, Gemini) with YOUR keys
- Complex decision trees NORA can't do natively
- Integration with external APIs or databases
- Multi-step processing with tool execution

**Configuration Example:**

```javascript
{
  "id": "custom-agent",
  "type": "customScriptAgent",
  "title": "Custom Routing Agent",
  "description": "Custom logic for workflow routing",
  "scriptPath": "C:/Users/Sam G/Documents/NORA/automation/agents/router.py",
  "scriptType": "auto-detect",  // or "python" or "node"
  "routeLabels": "approved, needs_revision",
  "userRequest": "Review the document and approve if quality standards are met",
  "workingDir": "C:/Users/Sam G/Documents/NORA/automation",
  "memoryFolderPath": "C:/Users/Sam G/Documents/NORA/automation/context",
  "filePattern": "*.txt;*.md;*.json",
  "maxMemoryFiles": 5,
  "sortBy": "modified",  // or "created"
  "maxRuntime": 60,
  "tools": [],
  "position": { "x": 450, "y": 300 }
}
```

**All Fields:**

| Field | Required | Description | Default |
|-------|----------|-------------|---------|
| `id` | ✅ | Unique node identifier | — |
| `type` | ✅ | Must be `"customScriptAgent"` | — |
| `title` | ✅ | Display name on canvas | — |
| `description` | ❌ | Short description text | `""` |
| `scriptPath` | ✅ | Absolute path to your .py or .js script | — |
| `scriptType` | ❌ | `"auto-detect"`, `"python"`, or `"node"` | `"python"` |
| `agentDirectory` | ❌ | Folder containing agent scripts (for script picker) | `""` |
| `workingDir` | ❌ | Directory script runs in (affects relative paths) | Script's folder |
| `routeLabels` | ❌ | Comma-separated route names: `"approve, reject, review"` | `""` (just success/error) |
| `userRequest` | ❌ | The task/prompt sent to your script | `""` |
| `memoryFolderPath` | ❌ | Folder containing context files to load | `""` |
| `filePattern` | ❌ | Semicolon-separated globs: `"*.json;*.html"` | `"*.txt;*.md;*.json;*.csv"` |
| `maxMemoryFiles` | ❌ | Max files to load from memory folder | `5` |
| `sortBy` | ❌ | `"modified"` or `"created"` | `"modified"` |
| `maxRuntime` | ❌ | Timeout in minutes | `300` |
| `tools` | ❌ | Tool definitions the script can request | `[]` |
| `debugMode` | ❌ | Show debug info on node | `false` |
| `position` | ✅ | `{ x, y }` canvas coordinates | — |

**Output Handles (Always Available):**
- `route_<label>` - One for each routeLabel (e.g., `route_approved`, `route_needs_revision`)
- `success` - Default success path (if no specific route)
- `error` - Script crashed or called emit_error()

**CRITICAL: API Key Management (.env File)**

Custom Script Agents manage their OWN API keys - NORA doesn't handle this. You MUST create a `.env` file.

**Setup .env file:**

1. Create `.env` in the SAME folder as your script:
```
C:/Users/Sam G/Documents/NORA/automation/agents/
├── design_reviewer.py
└── .env  ← CREATE THIS
```

2. Add your API keys:
```env
# .env file
ANTHROPIC_API_KEY=sk-ant-api03-your-key-here
OPENAI_API_KEY=sk-your-openai-key-here
GOOGLE_API_KEY=AIza-your-gemini-key-here
```

3. Load in your script (built into templates - no extra packages needed):
```python
import os
import sys

def load_env(env_path):
    """Load .env file - built-in, no python-dotenv needed"""
    if not os.path.exists(env_path):
        return
    with open(env_path, 'r') as f:
        for line in f:
            line = line.strip()
            if line and not line.startswith('#') and '=' in line:
                key, value = line.split('=', 1)
                os.environ[key.strip()] = value.strip()

# Load .env from script's directory
script_dir = os.path.dirname(os.path.abspath(__file__))
load_env(os.path.join(script_dir, '.env'))

# Now use your API keys
import anthropic
client = anthropic.Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))
```

**Security Notes:**
- `.env` stays on your machine - never uploaded
- Add `.env` to `.gitignore` if using version control
- Each agent can have its own `.env` file

---

> **⚠️ ANTHROPIC PROMPT CACHING — MANDATORY FOR LOOP AGENTS**
>
> When writing a CSA Python script that calls `client.messages.create()` in a loop (e.g. `for i in range(batch_count)`), you **MUST** add prompt caching. Without it, every iteration re-bills the identical system prompt at the full input rate.
>
> **Rule: cache when the same `system=` value appears in a loop.**
>
> ```python
> # ✗ WRONG — full system prompt billed every iteration
> response = client.messages.create(
>     model=MODEL, max_tokens=MAX_TOKENS,
>     system=system_prompt,      # plain string = no cache
>     messages=messages
> )
>
> # ✓ CORRECT — cache after first iteration, reads at 0.10× thereafter
> response = client.messages.create(
>     model=MODEL, max_tokens=MAX_TOKENS,
>     system=[{"type": "text", "text": system_prompt,
>              "cache_control": {"type": "ephemeral"}}],
>     messages=messages
> )
> ```
>
> **Cache-aware cost math (always use in loop agents):**
>
> ```python
> cache_read   = getattr(response.usage, "cache_read_input_tokens", 0) or 0
> cache_write  = getattr(response.usage, "cache_creation_input_tokens", 0) or 0
> total_input  = response.usage.input_tokens + cache_read + cache_write
> # Tiered pricing: uncached 1.0×, write 1.25×, read 0.10× (base input rate)
> uncached = max(0, total_input - cache_read - cache_write)
> usd = (
>     (uncached      * BASE_INPUT_RATE
>    + cache_write   * BASE_INPUT_RATE * 1.25
>    + cache_read    * BASE_INPUT_RATE * 0.10
>    + response.usage.output_tokens * OUTPUT_RATE) / 1_000_000
> )
> emit_cost(total_input, response.usage.output_tokens, usd)
> ```
>
> **Single-call agents (called once per workflow run): skip caching.** A cache write costs 1.25× with no guaranteed read within the 5-minute TTL — net cost increase.
>
> The shipped `agent_anthropic_claude.py` template already has this implemented (`build_cached_system` + `apply_cache_control`). Copy from it when creating new Anthropic loop agents.

---

> **⚠️ CRITICAL — Batch CSA Agents: Incremental State Saves (Timeout Resilience)**
>
> When a Custom Script Agent processes items in a loop (files, cards, URLs, rows, etc.), **write the state/status file to disk after every successful item** — not once at the end of the loop.
>
> If NORA's `maxRuntime` fires mid-run (or the process is killed), all in-memory updates are lost and the entire batch restarts from scratch on re-run.
>
> **Rule: write state inside the loop, after each item. Pair with a skip-check at the top.**
>
> ```python
> # ✗ WRONG — single write at end; everything lost on timeout
> for item in batch:
>     result = process(item)
>     item["status"] = "done"   # only in memory
>
> with open(state_path, "w") as f:   # ← only runs if ALL items finish
>     json.dump(state, f)
>
>
> # ✓ CORRECT — incremental write; timeout-safe
> for item in batch:
>     if item.get("status") == "done":   # ← skip already-processed items on re-run
>         continue
>
>     result = process(item)
>     item["status"] = "done"
>
>     with open(state_path, "w") as f:   # ← write after EVERY successful item
>         json.dump(state, f, indent=2)
> ```
>
> The `status == "done"` check makes the agent **idempotent**: re-running after a timeout resumes from where it left off instead of restarting from scratch.
>
> **This pattern is mandatory when the agent:**
> - Processes a list of items with per-item state (files, records, cards)
> - Makes expensive per-item calls (AI Vision, web scraping, uploads)
> - Could realistically hit `maxRuntime` before the full batch completes
>
> **Typical state objects:** `session.json`, `prediction_log.json`, `batch_state.json` — whatever JSON file tracks processed-vs-pending items. Write it after every success, not at the end.

---

**CRITICAL: Memory Files Structure**

NORA passes memory files as **objects with content already loaded**, NOT as file paths:

```python
# What you receive in start message:
config = start_msg.get("config", {})
memory_files = config.get("memoryFiles", [])  
# Returns: [{"name": "file.json", "content": "{...}"}]

# ✗ WRONG - Don't treat as file paths:
for file_path in memory_files:
    with open(file_path, "r") as f:  # FAILS!
        content = f.read()

# ✓ CORRECT - Access content directly:
for file_obj in memory_files:
    filename = file_obj["name"]      # "design_concept.json"
    content = file_obj["content"]    # Full file content as string
    data = json.loads(content)       # Parse the content
```

**How Memory Files Work:**
1. BEFORE your script runs, NORA:
   - Scans `memoryFolderPath` 
   - Matches files against `filePattern` (semicolon-separated)
   - Reads file contents into memory
   - Sorts by `sortBy` setting
   - Takes up to `maxMemoryFiles`
   - Passes content in start message

2. Your script receives pre-loaded content - no file I/O needed

**File Pattern Format:**
- Use **semicolons**: `"*.json;*.html;*.txt"` ✓
- NOT commas: `"*.json,*.html"` ✗

**Common Patterns:**
- `"*.txt;*.md"` - Text and Markdown
- `"*.csv;*.json"` - Data files
- `"*.py;*.js"` - Source code
- `"*.*"` - All files

**Communication Protocol Basics:**

Your script communicates via JSON on stdin/stdout:

```python
import json
import sys

def emit(event_type: str, **data):
    """Send event to NORA"""
    print(json.dumps({"event": event_type, **data}), flush=True)

def emit_log(message: str, level: str = "info"):
    emit("log", message=message, level=level)

def emit_thinking(iteration: int, message: str):
    emit("thinking", iteration=iteration, message=message)

def emit_complete(route: str, output: str):
    """MUST match a routeLabel or use 'success'"""
    emit("complete", route=route, output=output)

def emit_error(message: str):
    emit("error", message=message)

def read_message():
    """Read JSON from stdin"""
    line = sys.stdin.readline()
    if not line:
        return None
    return json.loads(line.strip())
```

**Start Message Structure:**
```python
start_msg = read_message()
# {
#   "action": "start",
#   "config": {
#     "routeLabels": ["approved", "needs_revision"],
#     "tools": [...],
#     "memoryFiles": [{"name": "file.json", "content": "..."}],
#     "userRequest": "Review the document",
#     "workingDir": "C:/..."
#   }
# }
```

**Routing Decision - CRITICAL:**
```python
# Route name MUST EXACTLY match routeLabels
# If routeLabels: "approved, needs_revision"

emit_complete(route="approved", output="Quality checks passed")     # ✓ CORRECT
emit_complete(route="needs_revision", output="Issues found")        # ✓ CORRECT

emit_complete(route="approve", output="...")      # ✗ WRONG - typo!
emit_complete(route="needs_review", output="...") # ✗ WRONG - not in routeLabels
```

**Complete Minimal Example:**

```python
#!/usr/bin/env python3
import json
import sys

def emit(event_type, **data):
    print(json.dumps({"event": event_type, **data}), flush=True)

def emit_complete(route, output):
    emit("complete", route=route, output=output)

def read_message():
    line = sys.stdin.readline()
    return json.loads(line.strip()) if line else None

def main():
    start_msg = read_message()
    config = start_msg.get("config", {})
    
    # Your logic here
    # ...
    
    # Route decision
    emit_complete(route="approved", output="Done")

if __name__ == "__main__":
    main()
```

### 6. Notepad Node (type: "notepad")

Documentation and annotations on the canvas. Does not execute — purely visual.

```javascript
{
  "id": "notes",
  "type": "notepad",
  "title": "Setup Instructions",
  "description": "Configuration guide",
  "notes": "SETUP:\n1. Install dependencies\n2. Configure API keys\n3. Update paths",
  "noteColor": "yellow",
  "noteLayer": "background",
  "width": 320,
  "height": 260,
  "position": { "x": 100, "y": 600 }
}
```

**All Fields:**

| Field | Required | Description | Default |
|-------|----------|-------------|---------|
| `id` | ✅ | Unique node identifier | — |
| `type` | ✅ | Must be `"notepad"` | — |
| `title` | ❌ | Header text | `"Note"` |
| `description` | ❌ | Short description (rarely used) | `""` |
| `notes` | ❌ | The note body text (supports URLs that become clickable links) | `""` |
| `noteColor` | ❌ | `"yellow"`, `"blue"`, `"green"`, `"pink"`, `"purple"`, `"gray"` | `"yellow"` |
| `noteLayer` | ❌ | `"background"` (behind nodes) or `"normal"` (in front) | `"background"` |
| `width` | ❌ | Width in pixels | `260` |
| `height` | ❌ | Height in pixels | `220` |
| `position` | ✅ | `{ x, y }` canvas coordinates | — |

### 7. AI Agent Node (type: "aiAgent")

Single-turn (or multi-turn) AI tool-calling node. The AI picks ONE tool to execute per turn.

```javascript
{
  "id": "classifier",
  "type": "aiAgent",
  "title": "Email Classifier",
  "description": "Classify incoming email and pick an action",
  "aiProvider": "gemini",
  "aiModel": "gemini-2.5-flash",
  "memoryFolderPath": "C:/Users/Sam G/Documents/NORA/automation/inbox",
  "filePattern": "*.txt;*.md;*.json;*.html",
  "sortBy": "modified",
  "maxMemoryFiles": 1,
  "tools": ["send_reply", "flag_urgent", "archive"],
  "customPrompt": "You are an email triage agent...",
  "conversationMode": "single-turn",
  "maxTurns": 5,
  "position": { "x": 450, "y": 300 }
}
```

**All Fields:**

| Field | Required | Description | Default |
|-------|----------|-------------|---------|
| `id` | ✅ | Unique node identifier | — |
| `type` | ✅ | Must be `"aiAgent"` | — |
| `title` | ✅ | Display name on canvas | — |
| `description` | ❌ | Short description text | `""` |
| `aiProvider` | ❌ | `"gemini"`, `"openai"`, or `"anthropic"` | `"gemini"` |
| `aiModel` | ❌ | Model identifier (or `"custom"` for custom model) | Provider default |
| `aiModelCustom` | ❌ | Custom model ID when `aiModel: "custom"` | `""` |
| `memoryFolderPath` | ❌ | Folder containing context files to load | `""` |
| `filePattern` | ❌ | Semicolon-separated globs: `"*.txt;*.html"` | `"*.txt;*.html"` |
| `sortBy` | ❌ | `"modified"` or `"created"` | `"modified"` |
| `maxMemoryFiles` | ❌ | Max files to load from memory folder | `1` |
| `tools` | ✅ | Array of tool names (strings) the agent can call | `[]` |
| `customPrompt` | ❌ | System prompt for the agent | `""` |
| `conversationMode` | ❌ | `"single-turn"` or `"multi-turn"` | `"single-turn"` |
| `maxTurns` | ❌ | Max turns in multi-turn mode | `5` |
| `debugMode` | ❌ | Show debug info on node | `false` |
| `position` | ✅ | `{ x, y }` canvas coordinates | — |

**Output Handles:** `"success"`, `"error"`, `"tool_<slugified-tool-name>"` (one per tool)

### 8. AI Router Node (type: "aiRouter")

Classifies content into categories using AI. Routes via edge **`label`** (not `sourceHandle`).

> **⚠️ `aiRouter` reads from `inputFolderPath` directly — it does NOT use the output of upstream nodes.** There is no "pipe output to router" mechanism. The router always reads the latest matching file from `inputFolderPath` when it executes, regardless of what ran before it.

> **⚠️ `categories` must be a plain string array.** Passing objects (e.g. `{ id, label, description }`) causes a React crash (error #31 — "Objects are not valid as a React child") when the workflow is loaded. Always use: `["marketing", "technical", "support"]`

> **⚠️ Dead fields — do not use:** `catchAll`, `aiCsvEnabled`, `aiCsvDir` appear in older examples and the UI schema but have **no runtime effect** in the workflow runner. Omit them.

```javascript
{
  "id": "router",
  "type": "aiRouter",
  "title": "Content Router",
  "description": "Classify content type",
  "aiProvider": "gemini",
  "aiModel": "gemini-2.0-flash-exp",
  "inputFolderPath": "C:/Users/Sam G/Documents/NORA/automation/inbox",
  "filePattern": "*.txt;*.html",
  "sortBy": "modified",
  "categories": ["summarize", "todo", "schedule", "email", "other"],
  "customPrompt": "Classify this document based on its primary purpose...",
  "temperature": 0.2,
  "maxTokens": 512,
  "position": { "x": 450, "y": 300 }
}
```

**All Fields:**

| Field | Required | Description | Default |
|-------|----------|-------------|---------|
| `id` | ✅ | Unique node identifier | — |
| `type` | ✅ | Must be `"aiRouter"` | — |
| `title` | ✅ | Display name on canvas | — |
| `description` | ❌ | Short description text | `""` |
| `aiProvider` | ❌ | `"gemini"`, `"openai"`, or `"anthropic"` | `"gemini"` |
| `aiModel` | ❌ | Model identifier (or `"custom"` for custom model) | Provider default |
| `aiModelCustom` | ❌ | Custom model ID when `aiModel: "custom"` | `""` |
| `inputFolderPath` | ✅ | Folder containing files to classify | — |
| `filePattern` | ❌ | Semicolon-separated globs: `"*.txt;*.html"` | `"*.txt;*.html"` |
| `sortBy` | ❌ | `"modified"` or `"created"` | `"modified"` |
| `categories` | ✅ | Array of classification category names | `[]` |
| `customPrompt` | ❌ | Additional prompt instructions for classification | `""` |
| `temperature` | ❌ | LLM temperature (0.0-1.0) | `0.2` |
| `maxTokens` | ❌ | Max output tokens | `512` |
| `aiCsvEnabled` | ❌ | ~~Log classifications to CSV file~~ — field exists in UI schema but has **no runtime effect** (not implemented in the workflow runner) | `false` |
| `aiCsvDir` | ❌ | ~~Directory for CSV output~~ — same, no runtime effect | `""` |
| `debugMode` | ❌ | Show debug info on node | `false` |
| `position` | ✅ | `{ x, y }` canvas coordinates | — |

**Routing:** Uses `label` on edges — the label must match a category name (case-insensitive).

### 9. Media Viewer Node (type: "media-viewer")

Displays images, video, audio, or documents on the canvas. Can auto-refresh to show the latest file in a folder.

```javascript
{
  "id": "preview",
  "type": "media-viewer",
  "title": "Latest Screenshot",
  "description": "Show most recent capture",
  "mediaUrl": "C:/Users/Sam G/Documents/NORA/automation/captures",
  "mediaType": "auto",
  "fileFilter": "*.png;*.jpg",
  "autoSelectLatest": true,
  "autoRefreshInterval": 10,
  "showInline": true,
  "autoplay": false,
  "controls": true,
  "position": { "x": 100, "y": 600 }
}
```

**All Fields:**

| Field | Required | Description | Default |
|-------|----------|-------------|---------|
| `id` | ✅ | Unique node identifier | — |
| `type` | ✅ | Must be `"media-viewer"` | — |
| `title` | ❌ | Display name on canvas | `"Media Viewer"` |
| `description` | ❌ | Short description text | `""` |
| `mediaUrl` | ❌ | Path to file or folder | `""` |
| `mediaType` | ❌ | `"auto"`, `"image"`, `"video"`, `"audio"`, `"pdf"`, `"document"` | `"auto"` |
| `fileFilter` | ❌ | Semicolon-separated globs (e.g., `"*.png;*.jpg"`) | `"*.*"` |
| `autoSelectLatest` | ❌ | Auto-display newest matching file in folder | `false` |
| `autoRefreshInterval` | ❌ | Refresh interval in seconds (0 = off) | `0` |
| `showInline` | ❌ | Show preview inline on node | `true` |
| `autoplay` | ❌ | Auto-play video/audio | `false` |
| `controls` | ❌ | Show media controls | `true` |
| `position` | ✅ | `{ x, y }` canvas coordinates | — |

## Edge Routing Rules

### Critical Edge Routing Patterns

**1. Condition Nodes → Use `label` field**

```javascript
{
  "id": "edge-1",
  "source": "condition-node",
  "target": "success-path",
  "type": "smoothstep",
  "label": "success"  // REQUIRED for routing
}
```

**2. AI Autonomous Agent → Use `sourceHandle` field**

```javascript
{
  "id": "edge-2",
  "source": "ai-agent",
  "target": "import-db",
  "type": "smoothstep",
  "sourceHandle": "complete"  // NOT label!
}
```

**3. Custom Script Agent → Use `sourceHandle` field**

```javascript
{
  "id": "edge-3",
  "source": "custom-agent",
  "target": "approval-flow",
  "type": "smoothstep",
  "sourceHandle": "route_approve"  // Matches routeLabels
}
```

**4. AI Agent Native → Use `sourceHandle` field**

```javascript
{
  "id": "edge-native",
  "source": "native-agent",
  "target": "post-process",
  "type": "smoothstep",
  "sourceHandle": "complete"  // "complete", "partial", or "error"
}
```

**5. Loop Edges → Use `label` with loop count**

```javascript
{
  "id": "edge-loop",
  "source": "end-of-loop",
  "target": "start-of-loop",
  "type": "smoothstep",
  "label": "loop:5"  // Repeats 5 times (max 50)
}
```

### Edge Routing Reference Table

| Node Type | Routing Field | Valid Values |
|-----------|---------------|--------------|
| Condition (status) | `label` | `"success"`, `"error"` |
| Condition (time-window) | `label` | `"in-window"`, `"out-of-window"` |
| Condition (day-check) | `label` | `"match"`, `"no-match"` |
| Condition (output-contains) | `label` | `"contains"`, `"not-contains"` |
| AI Router | `label` | Category names (case-insensitive) |
| AI Agent | `sourceHandle` | `"success"`, `"error"`, `"tool_<name>"` |
| AI Autonomous Agent | `sourceHandle` | `"complete"`, `"partial"`, `"needs-input"`, `"error"` |
| AI Agent Native | `sourceHandle` | `"complete"`, `"partial"`, `"error"` |
| Custom Script Agent | `sourceHandle` | `"route_<label>"`, `"success"`, `"error"` |
| Command Node | (none) | Single default output |

### Routing Pre-Flight Checklist

Before finalizing any workflow config, verify:

- [ ] Every **condition node** edge has the correct `label` (not `sourceHandle`)
- [ ] Every **AI agent** edge uses `sourceHandle` (not `label`)
- [ ] Edge labels/sourceHandles are **exact lowercase matches** (e.g., `"success"` not `"Success"`)
- [ ] **AI Router** edges use `label` matching a category name (case-insensitive)
- [ ] **AI Agent Native** edges use `sourceHandle` values: `"complete"`, `"partial"`, or `"error"`
- [ ] **Custom Script Agent** `sourceHandle` values are prefixed with `route_` (e.g., `"route_approved"` not `"approved"`)
- [ ] CSA `emit_complete(route=...)` values **exactly match** routeLabels (no typos)
- [ ] ALL output handles of AI agents and CSA nodes have connected edges (or workflow may hang)
- [ ] Condition edges that use `output-contains` spell the field `searchString` (not `searchText`)
- [ ] `numeric-threshold` conditions include both `threshold` and `operator`

## Script Organization

### MANDATORY: Automation Root Directory

> **HARD RULE — All generated files (workflows, scripts, agents, data) MUST be created under the automation root. NEVER create files outside this tree unless the user explicitly provides a different absolute path.**

```
C:/Users/Sam G/Documents/NORA/automation/
```

This is the single canonical root. Every path in this skill is relative to it.

**If the directory doesn't exist yet, create it before writing any files.**

### Required Subdirectory Structure

Register this folder in NORA settings to make workflows visible in the app:
- Edit: `C:\Users\Sam G\.nora\config\settings.json`
- Add `"C:/Users/Sam G/Documents/NORA/automation/workflows"` to the `workflowFolders` array

```
C:/Users/Sam G/Documents/NORA/automation/
├── workflows/          ← .js workflow config files go HERE
├── scripts/            ← all automation scripts go HERE
│   ├── data/
│   ├── email/
│   ├── reporting/
│   ├── notify/
│   ├── api/
│   ├── files/
│   ├── monitoring/
│   └── utils/
├── agents/             ← Custom Script Agent .py/.js files + .env
├── data/               ← runtime data (incoming, processing, archive, errors)
│   ├── incoming/
│   ├── processing/
│   ├── archive/
│   └── errors/
├── config/             ← schemas, templates
└── logs/               ← execution logs
```

### Path Rules

- **Workflows:** `C:/Users/Sam G/Documents/NORA/automation/workflows/<name>.js`
- **Scripts:** `C:/Users/Sam G/Documents/NORA/automation/scripts/<category>/<name>.py`
- **Agents:** `C:/Users/Sam G/Documents/NORA/automation/agents/<name>.py`
- **Agent .env:** `C:/Users/Sam G/Documents/NORA/automation/agents/.env`
- **NEVER** create scripts at the repo root, Desktop, Downloads, or random temp folders
- **NEVER** use `~/` or `%USERPROFILE%` — always use the full absolute path above
- **If user asks for a different location**, confirm the exact path before creating files

### Script Naming Conventions

**Use descriptive, action-oriented names:**
- ✅ `validate_customer_data.py`
- ✅ `send_daily_report.py`
- ✅ `archive_processed_files.py`
- ❌ `script1.py`
- ❌ `temp.py`

**Organize by capability:**
- Data operations → `scripts/data/`
- Notifications → `scripts/notify/`
- API integrations → `scripts/api/`
- File operations → `scripts/files/`
- Monitoring/logging → `scripts/monitoring/`

## Cron Schedule Configuration

### How Scheduling Works

Schedules are managed entirely through the **NORA Settings UI** (Settings → Scheduler tab). This skill cannot create or modify schedules programmatically — it can only help you *prepare* the inputs.

### Creating a Schedule

1. Open **Settings → Scheduler** tab
2. Click **Select Workflow** to choose a workflow config file
3. Pick a **schedule preset** from the dropdown — or choose **Custom** to enter your own cron expression
4. Enter a **label** describing the schedule (e.g., "Morning data sync")
5. Click **Add Schedule**

NORA shows a human-readable description of the cron expression (e.g., `0 9 * * 1-5` → "At 09:00 AM, Monday through Friday").

### Schedule Presets

| Preset | Cron Expression | Runs |
|--------|----------------|------|
| Every Hour | `0 * * * *` | On the hour, every hour |
| Daily at Midnight | `0 0 * * *` | Every day at 12:00 AM |
| Weekly (Sunday) | `0 0 * * 0` | Every Sunday at 12:00 AM |
| Weekdays at 9 AM | `0 9 * * 1-5` | Mon–Fri at 9:00 AM |
| Monthly (1st day) | `0 0 1 * *` | First of every month at 12:00 AM |
| Custom | *you specify* | Any valid cron expression |

### Common Custom Cron Patterns

```
# Every 15 minutes
*/15 * * * *

# Daily at 2:00 AM
0 2 * * *

# Every 6 hours
0 */6 * * *

# Every 30 minutes during business hours (9 AM - 5 PM)
*/30 9-17 * * *
```

### Cron Format

```
┌─── minute (0-59)
│ ┌─── hour (0-23)
│ │ ┌─── day of month (1-31)
│ │ │ ┌─── month (1-12)
│ │ │ │ ┌─── day of week (0-7, Sun=0 or 7)
│ │ │ │ │
* * * * *
```

> **Not sure about cron syntax?** Use **[crontab.guru](https://crontab.guru/)** — an online cron expression editor.

### Managing Schedules

- **View** all active schedules in the Scheduler tab (purple badge shows count)
- **Remove** a schedule by clicking **✕** next to it
- **Edit** is not supported — remove the old schedule and create a new one
- Schedules persist across app restarts (saved to `~/.nora/config/schedules.json`)

### Scheduler Constraints

- **Timezone:** All schedules run in **Eastern Time (America/New_York)**
- **App must be running:** Scheduled workflows only fire while the NORA desktop app is open
- **24/7 operation:** Enable **Start with Windows** + **Minimize to tray** in Settings → System
- **Background jobs:** Scheduled runs execute as background jobs — check results in Settings → Background Jobs or Execution History

## Workflow Positioning Guidelines

### Canvas Layout Strategy

**Horizontal Spacing:**
- 350-400px between sequential nodes
- Allows room for edge labels and visual clarity

**Vertical Spacing:**
- 120-150px for parallel branches
- 200px+ for major workflow sections

**Starting Position:**
- Main flow starts around `{ x: 100, y: 300 }`
- Notepad nodes at bottom: `{ y: 600+ }`

**Example Layout:**
```javascript
// Linear flow
{ "id": "start", "position": { "x": 100, "y": 300 } }
{ "id": "step2", "position": { "x": 450, "y": 300 } }
{ "id": "step3", "position": { "x": 800, "y": 300 } }

// Branching from condition
{ "id": "condition", "position": { "x": 450, "y": 300 } }
{ "id": "branch-a", "position": { "x": 800, "y": 200 } }
{ "id": "branch-b", "position": { "x": 800, "y": 400 } }
```

## AI Agent Script Template (Python)

### Custom Script Agent Template

```python
#!/usr/bin/env python3
"""
NORA Custom Script Agent Template
Communicates with NORA via JSON over stdin/stdout
"""
import json
import sys
import time
import os
from typing import Dict, Any

def emit(event_type: str, **data):
    """Send event to NORA workflow engine"""
    print(json.dumps({"event": event_type, **data}), flush=True)

def emit_log(message: str, level: str = "info"):
    """Log a message: info, warn, error, debug"""
    emit("log", message=message, level=level)

def emit_thinking(iteration: int, message: str):
    """Show progress step in UI"""
    emit("thinking", iteration=iteration, message=message)

def emit_complete(route: str, output: str):
    """Finish execution with routing decision"""
    emit("complete", route=route, output=output)

def emit_error(message: str):
    """Signal failure"""
    emit("error", message=message)

def emit_cost(input_tokens: int, output_tokens: int, cost: float):
    """Report AI usage (accumulates across multiple calls).

    ANTHROPIC + PROMPT CACHING: When caching is active, `response.usage.input_tokens`
    only counts tokens AFTER the cache breakpoint. Always report TOTAL input:

        cache_read = getattr(response.usage, "cache_read_input_tokens", 0) or 0
        cache_write = getattr(response.usage, "cache_creation_input_tokens", 0) or 0
        total_input = response.usage.input_tokens + cache_read + cache_write
        emit_cost(total_input, response.usage.output_tokens, usd)
    """
    emit("cost", inputTokens=input_tokens, outputTokens=output_tokens, cost=cost)

def read_message() -> Dict[str, Any]:
    """Read one JSON message from stdin"""
    line = sys.stdin.readline()
    if not line:
        return None
    return json.loads(line.strip())

def request_tool(tool_name: str, params: Dict[str, Any]) -> Dict[str, Any]:
    """Request tool execution and wait for result"""
    req_id = f"req_{tool_name}_{int(time.time() * 1000)}"
    emit("tool_request", id=req_id, tool=tool_name, params=params)
    
    result = read_message()
    if result and result.get("action") == "tool_result":
        return {
            "success": result.get("success", False),
            "output": result.get("output", ""),
            "durationMs": result.get("durationMs", 0)
        }
    return {"success": False, "output": "No response from tool", "durationMs": 0}

def main():
    # Read start message from NORA
    start_msg = read_message()
    if not start_msg or start_msg.get("action") != "start":
        emit_error("Expected start message")
        return
    
    config = start_msg.get("config", {})
    route_labels = config.get("routeLabels", [])  # e.g., ["approved", "needs_revision"]
    tools = config.get("tools", [])
    memory_files = config.get("memoryFiles", [])  # Objects: [{"name": "file.txt", "content": "..."}]
    user_request = config.get("userRequest", "")
    working_dir = config.get("workingDir", "")
    
    emit_log(f"Received request: {user_request[:100]}...")
    emit_log(f"Loaded {len(memory_files)} memory file(s)")
    emit_thinking(iteration=1, message="Analyzing request...")
    
    # Process memory files (if provided)
    for file_obj in memory_files:
        filename = file_obj["name"]
        content = file_obj["content"]
        emit_log(f"Processing {filename} ({len(content)} chars)")
        # Parse content as needed (json.loads, etc.)
    
    # YOUR AGENT LOGIC HERE
    # - Use any LLM provider (OpenAI, Anthropic, Gemini, etc.)
    # - Call tools via request_tool()
    # - Report progress via emit_thinking()
    # - Report costs via emit_cost()
    
    # Example routing decision - MUST match a route from routeLabels
    decision = "approved"  # Must be in route_labels, or use "success"
    emit_complete(route=decision, output="Analysis complete")

if __name__ == "__main__":
    try:
        main()
    except KeyboardInterrupt:
        emit_log("Agent interrupted", level="warn")
        sys.exit(0)
    except Exception as e:
        emit_error(f"Agent crashed: {str(e)}")
        sys.exit(1)
```

## Common Workflow Patterns

### Pattern 1: ETL Pipeline with Error Handling

```javascript
export const workflowBlocks = [
  {
    "id": "extract",
    "type": "script",
    "title": "Extract Data",
    "command": "python scripts/extract.py",
    "workingDir": "C:/etl",
    "position": { "x": 100, "y": 300 }
  },
  {
    "id": "check-extract",
    "type": "condition",
    "title": "Extraction OK?",
    "logicType": "status",
    "position": { "x": 450, "y": 300 }
  },
  {
    "id": "transform",
    "type": "script",
    "title": "Transform Data",
    "command": "python scripts/transform.py",
    "workingDir": "C:/etl",
    "position": { "x": 800, "y": 200 }
  },
  {
    "id": "error-notify",
    "type": "script",
    "title": "Send Error Alert",
    "command": "python scripts/alert.py --severity critical",
    "workingDir": "C:/etl",
    "position": { "x": 800, "y": 400 }
  }
];

export const workflowConnections = [
  {
    "id": "edge-1",
    "source": "extract",
    "target": "check-extract",
    "type": "smoothstep"
  },
  {
    "id": "edge-success",
    "source": "check-extract",
    "target": "transform",
    "type": "smoothstep",
    "label": "success"
  },
  {
    "id": "edge-error",
    "source": "check-extract",
    "target": "error-notify",
    "type": "smoothstep",
    "label": "error"
  }
];
```

### Pattern 2: Time-Based Routing

```javascript
{
  "id": "time-check",
  "type": "condition",
  "title": "Business Hours?",
  "logicType": "time-window",
  "startTime": "09:00",
  "endTime": "17:00",
  "timezone": "local",
  "position": { "x": 450, "y": 300 }
}

// Connections
{
  "source": "time-check",
  "target": "high-priority-path",
  "label": "in-window"
},
{
  "source": "time-check",
  "target": "low-priority-path",
  "label": "out-of-window"
}
```

### Pattern 3: Retry with Loop

```javascript
export const workflowConnections = [
  {
    "id": "edge-retry",
    "source": "api-call",
    "target": "wait-delay",
    "type": "smoothstep",
    "label": "loop:3"  // Retry up to 3 times
  }
];
```

## Troubleshooting Common Issues

### Issue: Edges not routing correctly

**Problem:** Workflow doesn't follow the expected path after a condition or AI agent.

**Solutions:**
1. **Check routing field type:**
   - Condition nodes → Use `"label"` field
   - AI agents → Use `"sourceHandle"` field
2. **Verify exact spelling and case:**
   - Status condition: `"success"` not `"Success"`
   - Time window: `"in-window"` not `"in_window"`
3. **Match sourceHandle to node output:**
   - AI Autonomous Agent: `"complete"`, `"partial"`, `"needs-input"`, `"error"`
  - AI Agent Native: `"complete"`, `"partial"`, `"error"`
   - Custom Script Agent: `"route_<label>"` where label matches routeLabels
4. **Custom Script Agent route MUST exactly match routeLabels:**
   - If routeLabels: `"approved, needs_revision"`
   - Script must call: `emit_complete(route="approved", ...)` or `emit_complete(route="needs_revision", ...)`
   - NOT: `emit_complete(route="approve", ...)` or `emit_complete(route="needs_review", ...)`
   - Check execution log for warnings: "Script returned unknown route"
5. **Connect ALL output handles:**
   - Custom Script Agent always has 4+ handles: `route_*` for each label, plus `success` and `error`
   - Must connect all handles or workflow may hang
6. **Memory files not loading:**
   - Check `memoryFolderPath` exists and contains matching files
   - Verify `filePattern` uses semicolons: `"*.json;*.html"` not commas
   - Check execution log for `memoryFileCount: 0`

### Issue: Scripts not found or failing

**Problem:** Command node reports "file not found" or script errors.

**Solutions:**
1. **Use absolute paths in command:**
   ```javascript
   "command": "python C:/Users/Sam G/Documents/NORA/automation/scripts/process.py"
   ```
2. **Set correct workingDir:**
   ```javascript
   "workingDir": "C:/Users/Sam G/Documents/NORA/automation"
   ```
3. **Use forward slashes (/) even on Windows:**
   ```javascript
   "workingDir": "C:/Users/Sam G/Documents/NORA/automation"  // ✅
   "workingDir": "C:\\automation"  // ❌ Escape issues
   ```

### Issue: Workflow not scheduling

**Problem:** Cron schedule doesn't trigger workflow execution.

**Solutions:**
1. **Verify NORA desktop app is running** (scheduled workflows only fire when app is open)
2. **Check schedule in Settings → Scheduler tab** (should show active schedules)
3. **Validate cron expression** at [crontab.guru](https://crontab.guru/)
4. **Remember timezone:** All schedules run in Eastern Time
5. **Enable system tray + auto-start** for 24/7 operation (Settings → System)

## Best Practices

### 1. Workflow Design

- ✅ **Use descriptive IDs:** `"fetch-customer-data"` not `"node1"`
- ✅ **Add notepad nodes with documentation:** Setup steps, API keys needed, schedule info
- ✅ **Include error handling paths:** Add `"error"` edges from critical nodes
- ✅ **Test individual nodes first:** Run nodes independently before full workflow
- ✅ **Use relative paths when possible:** Makes workflows more portable
- ✅ **Always add a script link on `script` nodes:** Every command node that runs a `.py`, `.js`, or other script file MUST include a `links` entry pointing to that script file with `file:///` prefix (e.g., `{ "label": "Open Script", "url": "file:///C:/full/path/to/script.py" }`). This enables one-click access from the canvas.

### 2. Script Organization

- ✅ **One script per capability:** Don't create monolithic scripts
- ✅ **Group by function:** Data scripts in `scripts/data/`, notifications in `scripts/notify/`
- ✅ **Include logging:** Add proper logging to all automation scripts
- ✅ **Make scripts idempotent:** Safe to run multiple times without side effects
- ✅ **Handle errors gracefully:** Exit with non-zero code on failure

### 3. Edge Routing

- ✅ **Always label condition edges:** Required for proper routing
- ✅ **Use sourceHandle for AI agents:** Not label field
- ✅ **Test routing logic:** Run workflow and verify correct paths followed
- ✅ **Document complex routing:** Use notepad nodes to explain branching logic

### 4. Scheduling

- ✅ **Consider execution time:** Don't schedule workflows too frequently
- ✅ **Avoid overlapping runs:** Previous run should complete before next starts
- ✅ **Use descriptive labels:** "Daily Customer Sync" not "Schedule 1"
- ✅ **Monitor execution history:** Check Settings → Execution History regularly
- ✅ **Set up email notifications:** Get alerts on failures (Settings → Gmail)

## Quick Reference

### Node Type Codes
- `"script"` → Command Node (run shell commands)
- `"condition"` → Condition Node (routing logic)
- `"wait"` → Wait Node (time delay)
- `"wait-until-time"` → Wait Until Time Node (schedule gate)
- `"aiRouter"` → AI Router Node (classify content)
- `"aiAgent"` → AI Agent Node (single tool decision)
- `"aiAutonomousAgent"` → AI Autonomous Agent (multi-step)
- `"aiAgentNative"` → AI Agent Native (provider-native tool-calling)
- `"customScriptAgent"` → Custom Script Agent (user script)
- `"media-viewer"` → Media Viewer (display files)
- `"notepad"` → Notepad Node (documentation)

### Routing Fields by Node Type
| Node Type | Field | Example |
|-----------|-------|---------|
| Condition | `label` | `"success"`, `"error"` |
| AI Router | `label` | `"summarize"`, `"email"` |
| AI Agent | `sourceHandle` | `"tool_send_reply"` |
| AI Autonomous | `sourceHandle` | `"complete"` |
| AI Agent Native | `sourceHandle` | `"complete"` |
| Custom Script | `sourceHandle` | `"route_approve"` |
| Loop | `label` | `"loop:5"` |

### File Locations
- Workflows: `.js` files anywhere accessible
- Workflow Folders: Must be registered in `~/.nora/config/settings.json` to appear in app
- Scripts: Organized in dedicated folders (e.g., `C:/Users/Sam G/Documents/NORA/automation/scripts/`)
- AI Agent Scripts: Separate folder (e.g., `C:/Users/Sam G/Documents/NORA/automation/agents/`)
- Schedules: Managed via NORA UI (stored in `~/.nora/config/schedules.json`)
- Settings: `~/.nora/config/settings.json`
- Execution History: `~/.nora/logs/`

### Resources
- Documentation: https://software.reibuys.com/nora-documentation/
- Example Workflows: `C:\Users\Sam G\Documents\NORA\example-workflows\`
- Cron Helper: https://crontab.guru/

## Implementation Checklist

When creating a new NORA workflow:

- [ ] Define workflow purpose and steps
- [ ] Create script directory structure
- [ ] Register workflow folder in `~/.nora/config/settings.json` (add to `workflowFolders` array)
- [ ] Write and test individual scripts
- [ ] Create workflow config file with all nodes
- [ ] Define all connections with proper routing (label vs sourceHandle)
- [ ] For every `aiAutonomousAgent` node: open `goalPrompt` with CRITICAL write_file enforcement line; specify **full absolute paths** for every output file (never just a filename — agents default to `aa-workdir`)
- [ ] Test workflow execution step-by-step
- [ ] Add notepad node with setup documentation
- [ ] Configure error handling paths
- [ ] Set up cron schedule if needed
- [ ] Enable email notifications for monitoring
- [ ] Test scheduled execution
- [ ] Document any API keys or environment variables needed

## Task Recipes

Common asks this skill should handle:

### Recipe: Build a New Workflow from Requirements

1. Clarify goals → identify nodes needed (command, condition, AI agent, etc.)
2. Create script directory under `C:/Users/Sam G/Documents/NORA/automation/scripts/<project>/`
3. Scaffold scripts for each command/tool node — **all under the automation root**
4. Create `.js` workflow config in `C:/Users/Sam G/Documents/NORA/automation/workflows/`
5. Add a notepad node documenting setup steps, required env vars
6. Register workflow folder in `~/.nora/config/settings.json` if new

### Recipe: Add or Explain a Cron Schedule

1. Help user pick the right cron expression (use presets table or [crontab.guru](https://crontab.guru/))
2. Walk through: Settings → Scheduler → Select Workflow → Enter Expression → Add Label → Save
3. Remind: Eastern Time, app must stay open, no in-place edit

### Recipe: Audit / Fix Routing on a Broken Workflow

1. Read the workflow config
2. For each edge, check node type → verify `label` vs `sourceHandle` usage
3. Cross-check CSA routeLabels against `emit_complete(route=...)` calls in scripts
4. Flag any disconnected agent output handles
5. Run the routing pre-flight checklist above

### Recipe: Scaffold Scripts for Missing Nodes

1. Identify command nodes with placeholder or missing scripts
2. Create scripts in `C:/Users/Sam G/Documents/NORA/automation/scripts/<category>/` — **nowhere else**
3. Use absolute paths in node `command` or set `workingDir` to the automation root
4. For CSA nodes, generate from the Python template in this skill and save to `automation/agents/`

### Recipe: Add a Cleanup Node Before a Run

Use this pattern to archive stale output files before a new workflow run so results never mix across runs.

**1. Copy the utility script** to your workflow's scripts folder:
```
user-tools/cleanup_output.py  →  C:/Users/Sam G/Documents/NORA/automation/scripts/utils/cleanup_output.py
```

**2. Create a config JSON** (save alongside your workflow):
```json
{
  "folders": [
    "C:/Users/Sam G/Documents/NORA/automation/output/my-project"
  ],
  "patterns": ["*"],
  "max_archives": 10,
  "dry_run": false
}
```
Config options:

| Field | Default | Description |
|-------|---------|-------------|
| `folders` | *(required)* | Array of folder paths to clean |
| `patterns` | `["*"]` | Glob patterns to match (e.g. `["*.txt", "*.csv"]`) |
| `archive_base` | `<folder>/_archive` | Custom archive root (overrides per-folder default) |
| `max_archives` | `10` | Max snapshots to keep; oldest pruned automatically (0 = unlimited) |
| `dry_run` | `false` | Print what would move without actually moving anything |

**3. Add a `script` node as the first node in your workflow:**
```javascript
{
  "id": "cleanup",
  "type": "script",
  "title": "Clean Output Folder",
  "description": "Archive previous run files before starting",
  "command": "python \"C:/Users/Sam G/Documents/NORA/automation/scripts/utils/cleanup_output.py\" --config \"C:/Users/Sam G/Documents/NORA/automation/workflows/my-project/cleanup_config.json\"",
  "workingDir": "C:/Users/Sam G/Documents/NORA/automation",
  "links": [
    { "label": "Open Script", "url": "file:///C:/Users/Sam G/Documents/NORA/automation/scripts/utils/cleanup_output.py" },
    { "label": "Config", "url": "file:///C:/Users/Sam G/Documents/NORA/automation/workflows/my-project/cleanup_config.json" }
  ],
  "position": { "x": 100, "y": 300 }
}
```

**4. Wire the edge to the next node:**
```javascript
{ "source": "cleanup", "target": "step-1", "label": "default" }
```

> **Optional: Add error routing** — The script always exits `0` and prints `CLEANUP_COMPLETE` or `CLEANUP_ERROR`. Add a condition node after cleanup to catch errors:
> ```javascript
> // Condition node checking cleanup script output
> { "logicType": "output-contains", "expectedOutput": "CLEANUP_ERROR" }
> ```

**Archive layout** — files are moved to `<folder>/_archive/YYYY-MM-DD_HH-MM-SS/` so every run is recoverable.

## Scope & Maintenance

### What This Skill Can Do

- **Generate** workflow config files (`.js`) with correct schema
- **Create** scripts (Python, Node.js, PowerShell) organized in dedicated directories
- **Guide** schedule setup through NORA’s Scheduler UI
- **Validate** edge routing against node-type rules
- **Scaffold** Custom Script Agent scripts from the template

### What This Skill Cannot Do Directly

- **Runtime debugging** — use the NORA UI (execution logs, debug mode)
- **Create/modify/delete schedules programmatically** — schedules.json is UI-managed
- **Start or stop workflows** — NORA desktop app handles execution
- **Manage AI provider API keys** — stored in NORA Settings or per-agent `.env` files

### Source of Truth

The canonical copy of this SKILL.md lives at:
```
<repo-root>/ai_conditional_logic-plan-sg/SKILL.md
```

Mirrored copies in other locations (e.g., `C:\Users\Sam G\Documents\NORA\`, `.claude` path) should be refreshed from this canonical copy after updates.

Field names and defaults in this skill were last verified against the codebase on **2026-05-27**.