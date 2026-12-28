# LAZY 5.5 compatibility candidate review

**Track:** `testing/5.5-compatibility-python314-ollama-qwen-vosk`  
**Baseline:** LAZY 5.4.1 on each repository's `main` branch  
**Decision:** HOLD — test track prepared; no supporting-software version approved or replaced.

## Separation and rollback

The production `main` branch is intentionally unchanged. This review exists only on the compatibility-testing branch. The candidate application branch in `BradleyGother/LAYZ` contains a test-only Python 3.14 dependency profile and a Windows CI workflow. The production requirements file and installer remain untouched.

## Candidate test matrix

| Component | Candidate under review | Current gate |
|---|---|---|
| Python | 3.14.11 x64 | HOLD — Windows CI must install all dependencies and pass unit tests |
| Pillow | 13.x | HOLD — candidate dependency change; test PyAutoGUI/PyScreeze integration |
| Ollama | 0.40.26 Windows (research candidate) | HOLD — do not upgrade the working PC; test on isolated Windows VM/device |
| Vosk Python package | 0.3.45 | HOLD — install/import and real microphone recognition test |
| Vosk model | vosk-model-small-en-us-0.15 | HOLD — verify archive digest, offline extraction and real recognition |
| Qwen text | qwen2.5:3b | HOLD — local offline inference and model digest test; separate redistribution licence review |
| Qwen vision | qwen2.5vl:3b | HOLD — local offline image inference and model digest test |

## What the automated test can prove

The Windows GitHub Actions workflow on the LAZY candidate branch checks candidate Python installation, dependency resolution, required imports and the existing LAZY unit tests. It cannot prove the user's physical microphone, speakers, GPU, offline installer, or local process shutdown behaviour.

## Required manual integration gates

1. Record the current Ollama version and model digests before any isolated test.
2. Install the candidate Ollama version only in a disposable Windows VM or separate test machine.
3. Pull/import both exact Qwen tags and test LAZY's chat and vision API calls.
4. Verify offline operation after disconnecting the network.
5. Test Vosk capture/transcription and pyttsx3 speech output on actual Windows audio hardware.
6. Close the LAZY browser tab and use the explicit Close LAZY control; verify the server, microphone and speech stop.
7. Test clean installation and rollback while leaving the production LAZY 5.4.1 folder and its `.env`, `.venv`, and `models` untouched.
8. Review model licence and redistribution terms before publishing any offline model bundle.

## Approval policy

A passing CI run is not blanket approval. Each exact application, package and model version remains HOLD until its applicable tests pass and the owner explicitly approves it. No installer, model payload or replacement dependency has been published by this review.
