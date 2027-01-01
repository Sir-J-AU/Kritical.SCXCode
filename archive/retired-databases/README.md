# Scripts that can no longer run

These need the database KriticalSCXCodeStore. It was on no SQL Server we have when that was checked on 27 December 2026, and it is not coming back.
Nothing in our repos, the scheduled tasks or hooks on BREAKPOINT, or any document that tells people what to run was still calling them on 1 January 2027.
They are kept for reference. Older documents may still list them under their old folder.

| Script | Was in | Database it needed |
|---|---|---|
| Invoke-KritGitBlobArchaeology.py | lens | KriticalSCXCodeStore |
| Invoke-KritGitBlobArchaeologyExtended.py | lens | KriticalSCXCodeStore |
| Invoke-KritLensDiff.py | lens | KriticalSCXCodeStore |
| Invoke-KritNetlinkAnimationParity.py | lens | KriticalSCXCodeStore |
| Invoke-KritOverlayDeepMine.py | lens | KriticalSCXCodeStore |
| Invoke-KritScxCommentEval.py | lens | KriticalSCXCodeStore |
| Invoke-KritScxCorpusMine.py | lens | KriticalSCXCodeStore |
| Invoke-KritScxCorpusMine.test.py | lens | KriticalSCXCodeStore |
| Invoke-KritScxLensBrainEmitAll.py | lens | KriticalSCXCodeStore |
| Invoke-KritScxSecurityMine.py | lens | KriticalSCXCodeStore |
| Invoke-KritScxSourceIngest.py | lens | KriticalSCXCodeStore |
| Invoke-KritShopifyBaselineDiff.py | lens | KriticalSCXCodeStore |
| Invoke-KritThemeDeltaArchaeology.py | lens | KriticalSCXCodeStore |
| Invoke-KritVersionComponentMine.py | lens | KriticalSCXCodeStore |
| Export-KritScxStore.ps1 | install | KriticalSCXCodeStore |
| Invoke-KritScxLensFull.ps1 | install | KriticalSCXCodeStore |
| Invoke-KritScxLensIngest.ps1 | install | KriticalSCXCodeStore |
| lens_ingest.py | install | KriticalSCXCodeStore |
