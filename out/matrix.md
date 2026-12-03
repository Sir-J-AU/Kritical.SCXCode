# Kritical SCX — Multi-Model Parallel Mux Matrix

> 2026-07-05 16:40:40 UTC · (c) 2026 Kritical Pty Ltd. All rights reserved.

**Question:** How does the SCX agentic shim decide which codex tools to flatten, and how does it handle plan-gated server tools like web_search? Cite specific code behaviour.

**Corpus:** sqlite:C:\Users\joshl\.kritical-scx\scxcode-store.db (5 candidate files)

## Per-model comparative report

| Model | Real ceiling (tok) | Injected chars | Est. tokens | Files | Prompt→Completion | Latency | Status |
|---|---:|---:|---:|---:|---|---:|---|
| DeepSeek-V3.1 | 129,000 | 26,848 | 6,712 | 5 | 8066→430 | 5.7s | OK |
| MiniMax-M2.7 | 195,000 | 26,848 | 6,712 | 5 | 7722→700 | 2.5s | OK |
| gpt-oss-120b | 108,000 | 26,848 | 6,712 | 5 | 7759→700 | 1.6s | OK |

**Parallelism:** 5.7s wall vs 9.8s serial stream-time (3/3 models OK).

### DeepSeek-V3.1

Based strictly on the retrieved Kritical SCX source context:

The SCX agentic shim decides which tools to flatten using the `flattenTool` function, which handles different tool types as follows:

**Tool Flattening Logic:**
- **Function tools** (`type: 'function'`) pass through unchanged
- **Local tools** (`local_shell`, `custom`, `freeform`) are converted to function tools with their names preserved
- **Namespace tools** (`type: 'namespace'`) are flattened by spreading their inner function tools
- **Server tools** (like `web_search`) are handled differently based on context

**Plan-Gated Server Tool Handling:**
Server tools (including `web_search`) are managed through the `SERVER_TOOLS` Set which contains all SCX-accepted server tool types. The shim:
- Keeps server tools normally during initial requests (`dropServer = false`)
- **Drops server tools on retry** when `dropServer = true` (triggered by plan-gate errors)

This is implemented in the `flattenTool` function:
```javascript
if (SERVER_TOOLS.has(type)) return dropServer ? [] : [t];  // plan-gated; drop on retry
```

**Plan-Gate Error Detection:**
The shim uses `isPlanGateError()` to detect SCX plan-gate 400 errors by checking for specific error messages:
- "The model `gpt-oss-120b` is not available on your current plan."
- `{"code":"model_not_in_plan"}`
- Other 400 errors are not treated as plan-gate errors

**Retry Mechanism:**
When a plan-gate error is detected, the request is retried with `dropServer = true`, which removes all server tools from the tool array while preserving local function tools.

The transformation occurs in `transformRequestBody()` which calls `flattenTool` for each tool in the array, and the `dropServer` parameter controls whether server tools are included or excluded from the final tool list sent to SCX.

### MiniMax-M2.7

## SCX Agentic Shim — Tool Flattening & Plan-Gate Handling

### 1. The Decision Logic: `flattenTool(t, dropServer)`

The shim's core function (`scx-agentic-shim.mjs`) branches on tool `type` exactly as follows:

```js
function flattenTool(t, dropServer) {
  if (!t || typeof t !== 'object') return [t];
  const type = t.type;

  if (SERVER_TOOLS.has(type)) return dropServer ? [] : [t];   // ← plan-gated server tools
  if (type === 'function') return [t];                         // ← already SCX-compatible
  if (type === 'namespace' && Array.isArray(t.tools)) {        // ← namespace grouping
    return t.tools.flatMap((inner) => {
      if (inner && inner.type === 'function') return [inner];
      const fn = inner && inner.function ? inner.function : inner;
      return [{ type: 'function

### gpt-oss-120b

**How the shim decides what to flatten**

1. **List of “server” tools** – the shim first defines the set of tool types that SCX recognises as *server‑side* (plan‑gated) tools:

```js
const SERVER_TOOLS = new Set([
  'web_search', 'code_interpreter', 'file_retrieval', … // 30+ entries
]);
```

2. **`flattenTool(t, dropServer)`** – each tool that comes from Codex is passed through this function.

   * **Server‑tool case** – the first `if` checks whether the tool’s `type` is in `SERVER_TOOLS`.  
     ```js
     if (SERVER_TOOLS.has(type)) return dropServer ? [] : [t];
     ```
     * If `dropServer` is **false** (the normal request) the tool is **kept unchanged** (`[t]`).  
     * If `dropServer` is **true** (a retry after a plan‑gate error) the tool is **dropped** (`[]`).

   * **Already‑a function** – `type === 'function'` is returned unchanged.

   * **Namespace grouping** – when `type === 'namespace'` the shim “flattens” the inner array:
     ```js
     if (type === 'namespace' && Array.isArray(t.tools)) {
       return t.tools.flatMap((inner) => {
         if (inner && inner.type === 'function') return [inner];
         const fn = inner

## Cross-model synthesis

*Synthesised by DeepSeek-V3.1 from 3 answers in 2.0s.*

The SCX agentic shim decides which tools to flatten using the `flattenTool(t, dropServer)` function, which processes tools based on their type:

**Server Tools Handling**: The shim maintains a `SERVER_TOOLS` Set containing all SCX-recognized server tool types (including `web_search`). When encountering these tools:
- If `dropServer` is false (initial request), server tools are kept unchanged: `return [t]`
- If `dropServer` is true (retry after plan-gate error), server tools are dropped: `return []`

**Other Tool Types**:
- Function tools (`type: 'function'`) pass through unchanged
- Namespace tools (`type: 'namespace'`) are flattened by spreading their inner function tools
- Local tools (`local_shell`, `custom`, `freeform`) are converted to function tools with preserved names

**Plan-Gate Error Detection**: The shim uses `isPlanGateError()` to detect specific 400 errors indicating plan restrictions, including messages containing "The model `gpt-oss-120b` is not available on your current plan" or `{"code":"model_not_in_plan"}`.

**Retry Mechanism**: When a plan-gate error is detected, the request is retried with `dropServer = true`, removing all server tools from the final tool array sent to SCX while preserving local function tools.
