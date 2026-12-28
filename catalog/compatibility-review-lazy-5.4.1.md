# LAZY 5.4.1 — supporting software compatibility review

**Review date:** 2026-12-28  
**Decision:** HOLD — no supporting-software version replacement or binary publication approved.

## What was checked

The current LAZY 5.4.1 repository specifies Windows 10/11, Python 3.10+, local Ollama models `qwen2.5:3b` and `qwen2.5vl:3b`, and downloads `vosk-model-small-en-us-0.15` from the Vosk project. Its Python requirements are version ranges, not a tested lockfile.

## Findings

| Component | Evidence | Decision |
|---|---|---|
| Python | LAZY says Python 3.10+. Python 3.10 reached end of life on 2026-10-01; 3.10.22 is source-only and has no Windows installer. A supported newer runtime must be tested against every pinned dependency and the BAT scripts. | **HOLD** |
| Ollama | Official Windows docs require Windows 10 22H2 or newer and note at least 4 GB for the application, plus separate model storage. The Qwen2.5-VL 3B model page states Ollama 0.7.0 is required. This is a minimum constraint, not approval of a chosen release. | **HOLD** |
| Vosk English model | LAZY already uses `vosk-model-small-en-us-0.15`. Vosk lists it at about 40 MB under Apache 2.0. Verify the exact downloaded archive hash and test extraction and recognition before mirroring. | **HOLD** |
| Qwen2.5 3B | The model tag exists and is about 1.9 GB. Its published model page identifies a Qwen Research License Agreement. Redistribution in an offline bundle needs a licence review. | **HOLD — redistribution review** |
| Qwen2.5-VL 3B | The model tag exists and is about 3.2 GB; the model page lists Apache 2.0 and says Ollama 0.7.0 is required. Offline export/import and LAZY integration still need testing. | **HOLD** |

## Required before PASS

1. Select a supported Python runtime only after testing all packages in `lazy/v5.4/requirements.txt`, the `py` launcher assumptions, venv creation, voice dependencies and the Windows scripts.
2. Test a specific Ollama Windows release on Windows 10 22H2+ and Windows 11, including both exact model tags, LAZY API calls, and the browser-close/shutdown behaviour.
3. Verify archive/model digests and licensing for every package.
4. Test offline installation from a clean Windows environment with networking disabled.
5. Preserve the current working versions and define rollback steps before any upgrade.

## Sources

- [Ollama Windows requirements and install documentation](https://github.com/ollama/ollama/blob/main/docs/windows.mdx)
- [Ollama qwen2.5vl:3b model page](https://ollama.com/library/qwen2.5vl:3b)
- [Ollama qwen2.5:3b model page and licence](https://ollama.com/library/qwen2.5:3b)
- [Python 3.10.22 lifecycle notice](https://www.python.org/downloads/release/python-31022/)
- [Vosk model catalogue and licences](https://alphacephei.com/vosk/models)

**No newer Python or Ollama installer has been selected, approved, or uploaded. No model payload has been redistributed.**
