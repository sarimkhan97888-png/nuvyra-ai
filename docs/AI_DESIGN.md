# NUVYRA AI — architecture and roadmap

## Product architecture

1. Android client: chat UI, settings, local conversation display.
2. Inference layer: initially a configurable compatible endpoint; later a local open-weight model runtime.
3. Model: select a compact permissively licensed model after checking its current licence, quantization and device requirements.
4. Memory: user-controlled local conversation history first; later a separate opt-in memory store with view, edit and delete controls.
5. Retrieval: optional document indexing with source labels and untrusted-content handling.
6. Tools: web search and file operations only after explicit permission and safe implementations.

## Milestones

- M0 (included): Android shell, chat UI, offline demo mode, optional compatible endpoint, CI APK build.
- M1: integrate a small open-weight model using a maintained Android-compatible runtime; test on actual device RAM/storage.
- M2: implement local history and transparent memory controls.
- M3: add PDF/text retrieval with citations and prompt-injection resistance.
- M4: add speech and image input only after choosing compatible models and checking device constraints.
- M5: research fine-tuning on curated/licensed data. Keep evaluation, safety tests and rollback checkpoints.
- M6: only consider pretraining a foundation model from random initialization if compute, dataset rights, budget and ML expertise are available.

## Important distinction

Fine-tuning an open-weight model can make it more useful for a domain or style, but it does not make the base model's original training or weights wholly created by this project. Training a language model from random initialization is a separate, much larger project.
