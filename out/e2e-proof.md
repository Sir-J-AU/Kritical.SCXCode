# Kritical SCXCode E2E Proof

Generated UTC: 2026-07-09T02:22:23.2190798Z

| Check | Status | Detail |
|---|---|---|
| free provider registry paired test | PASS |   PASS free priority puts Mistral before 500K providers  8 passed, 0 failed |
| PowerShell parses free-router\scripts\Import-KritSecretsToEnv.ps1 | PASS |  |
| PowerShell parses free-router\scripts\Install-KritAgentPack.ps1 | PASS |  |
| PowerShell parses free-router\scripts\Start-KritFreeRouter.ps1 | PASS |  |
| PowerShell parses free-router\scripts\Update-KritOpenRouterFreeModels.ps1 | PASS |  |
| PowerShell parses free-router\scripts\Export-KritModelParameterMatrix.ps1 | PASS |  |
| PowerShell parses free-router\scripts\Invoke-KritOpenRouterBatch.ps1 | PASS |  |
| PowerShell parses free-router\scripts\Test-KritOpenRouterPath.ps1 | PASS |  |
| PowerShell parses install\Add-KritAgenticRepo.ps1 | PASS |  |
| PowerShell parses install\Initialize-KritScxBackingStore.ps1 | PASS |  |
| PowerShell parses install\Install-KritAiCLIs.ps1 | PASS |  |
| PowerShell parses install\Invoke-KritCodingTool.ps1 | PASS |  |
| PowerShell parses install\Invoke-KritCodingSystem.ps1 | PASS |  |
| PowerShell parses install\Invoke-KritCodingGate.ps1 | PASS |  |
| PowerShell parses install\Start-KritCodingQueueRunner.ps1 | PASS |  |
| PowerShell parses install\Test-KritCodingSystem.ps1 | PASS |  |
| PowerShell parses install\Test-KritPythonEnvironment.ps1 | PASS |  |
| PowerShell parses mux\Invoke-KritScxMux.ps1 | PASS |  |
| PowerShell parses ps-module\Kritical.PS.NodeClientAPI.psm1 | PASS |  |
| JSON parses free-router\config\free-providers-registry.json | PASS |  |
| JSON parses free-router\agent-packs\kritical-free-router.agent-pack.json | PASS |  |
| JSON parses free-router\agent-packs\scx-native.agent-pack.json | PASS |  |
| JSON parses free-router\agent-packs\kritical-agentic-mega-pipeline.agent-pack.json | PASS |  |
| JSON parses free-router\agent-packs\kritical-mcp-tools.bundle.json | PASS |  |
| JSON parses free-router\config\free-agentic-model-catalog.json | PASS |  |
| JSON parses free-router\config\coding-tool-runtime-registry.json | PASS |  |
| JSON parses free-router\agents\deepcode.config.json | PASS |  |
| Python supervisor/matrix compile | PASS |  |
| SQLite backing store initializes | PASS | C:\Users\joshl\AppData\Local\Temp\kritical-scxcode-e2e-proof.db Backing store initialized. SQLite: C:\Users\joshl\AppData\Local\Temp\kritical-scxcode-e2e-proof.db |
| mixed supervisor dry-run validates both planes | PASS | ## scx-minimax validated scx-minimax -> https://api.scx.ai/v1 model=MiniMax-M2.7 key_env=SCX_API_KEY   report written: C:\Users\joshl\AppData\Local\Temp\kritical-scxcode-supervisor-proof.md |
| agent pack installs kritical-free-router | PASS | Installed Kritical Free Router Agent Pack snippets to C:\Users\joshl\AppData\Local\Kritical\SCXCode\agent-packs\kritical-free-router Kill switch: delete C:\Users\joshl\AppData\Local\Kritical\SCXCode\agent-packs\kritical-free-router; native tools can keep or ignore these snippets independently. |
| agent pack installs scx-native | PASS | Installed SCX.ai Native Agent Pack snippets to C:\Users\joshl\AppData\Local\Kritical\SCXCode\agent-packs\scx-native Kill switch: delete C:\Users\joshl\AppData\Local\Kritical\SCXCode\agent-packs\scx-native; native tools can keep or ignore these snippets independently. |
| agent pack installs kritical-agentic-mega-pipeline | PASS | Installed Kritical Agentic Mega Pipeline snippets to C:\Users\joshl\AppData\Local\Kritical\SCXCode\agent-packs\kritical-agentic-mega-pipeline Kill switch: delete C:\Users\joshl\AppData\Local\Kritical\SCXCode\agent-packs\kritical-agentic-mega-pipeline; native tools can keep or ignore these snippets independently. |
| target repo agentic bootstrap writes instructions and MCP bundle | PASS | Instructions : C:\Users\joshl\AppData\Local\Temp\kritical-scxcode-agentic-repo-proof\.kritical\AGENT-INSTRUCTIONS.md Supervisor   : C:\Users\joshl\AppData\Local\Temp\kritical-scxcode-agentic-repo-proof\.kritical\supervisor\run-superviso                r.ps1 KillSwitch   : Delete C:\Users\joshl\AppData\Local\Temp\kritical-scxcode-agentic-repo-proof\.kritical  |
| Kritical CodingSystem readiness checker emits JSON | PASS |   } } Report: C:\Users\joshl\AppData\Local\Temp\kritical-coding-system-status.json |
| Kritical CodingSystem queue runner drains one dry-run task | PASS | Completed queue item E2E-QUEUE-001 -> C:\Users\joshl\OneDrive - Kritical Pty Ltd\Github\Kritical.SCXCode\out\coding-runs\E2E-QUEUE-001\supervisor.md |
| coding tool executable probe emits report | PASS | version_ok   : False help_ok      : False version      : @{ok=False; command=hermes; present=False; error=not found on PATH} help         :   |
| queue runner probes local coding tool executables | PASS | Completed queue item E2E-TOOL-001 -> C:\Users\joshl\OneDrive - Kritical Pty Ltd\Github\Kritical.SCXCode\out\coding-runs\E2E-TOOL-001\supervisor.md |
| queue runner marks validated_good only after gate passes | PASS | Completed queue item E2E-GATE-001 -> C:\Users\joshl\OneDrive - Kritical Pty Ltd\Github\Kritical.SCXCode\out\coding-runs\E2E-GATE-001\supervisor.md |
| model parameter matrix exports | PASS |  Json                                                                                               Markdown ----                                                                                               --------             C:\Users\joshl\OneDrive - Kritical Pty Ltd\Github\Kritical.SCXCode\out\model-parameter-matrix.json C:\Users\joshl\OneD…  |
| Python environment audit emits JSON | PASS |     "note": "Deep package inspection skipped by default; run python -m pip show <package> manually when needed."   },   "conclusions": [] } Report: C:\Users\joshl\AppData\Local\Temp\kritical-python-env-audit.json |
| OpenRouter batch offload dry-run emits receipts | PASS |   "failed": 0,   "out_dir": "C:\\Users\\joshl\\AppData\\Local\\Temp\\kritical-openrouter-batch-proof",   "results": [] } Summary: C:\Users\joshl\AppData\Local\Temp\kritical-openrouter-batch-proof\summary.json |
| direct OpenRouter free path proves zero-price model and optional chat | SKIP | OPENROUTER_API_KEY absent; run free-router\scripts\Import-KritSecretsToEnv.ps1 -Mode Load -ProcessOnly to enable this optional lane |
| VS Code extension builds | SKIP | -SkipBuild supplied |
| live SCX surface probe | SKIP | run with -Live |

Summary: 42 passed, 0 failed, 3 skipped.
