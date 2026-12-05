# MiniMax Russian automotive corpus: 402 successful WAV

This is additional synthetic training audio for the existing lightweight Vosk48 work. It is not a new model or APK. Keep the current lightweight weights/settings/IPC and working navigation, named-radio, contact and follow-up paths; this handoff does not authorize replacing them with source2/rev5 or changing Voice routing.

## Contents and provenance

- 402 WAV: 201 female `Russian_BrightHeroine`, 201 male `Russian_ReliableMan`.
- Engine MiniMax, model `speech-2.8-turbo`, Russian `ru-RU`.
- PCM16 LE, mono,16000Hz, each at most8seconds; all files contain nonzero audio signal.
- Typed action/parameter labels cover28 automotive actions. `params` retains absolute/max/relative semantics; it is not permission to bypass fresh local CI validation.
- All recordings are train-only derivatives of the pinned202 training phrases. None of the101 original holdout phrases were synthesized. These voices cannot be called unseen evaluation speakers for this corpus.
- Actual run:404 claimed jobs,402 successful,2 timeouts,0 unknown outcomes,0 undispatched jobs. No automatic replay of failed jobs.

Missing due to timeout (no WAV exists):

- `Russian_BrightHeroine-car-0223`
- `Russian_ReliableMan-car-0125`

The original505 recordings and the earlier202 Piper Irina recordings remain unchanged. These are MiniMax recordings, not Edge/Piper/Qwen recordings. No recognition-accuracy, new training result, physical microphone, or vehicle result is claimed here.

## Integrity and import

ZIP: `minimax-ru-402-20261205.zip`,27732241bytes, SHA-256 `5e1e45eb5b81946a6b59dfcfb26ba3f382e85b8894d2283eea7546d93faca852`.

TSV: `stt-import.tsv`, SHA-256 `839ba2cd339eecb3f2cf83866a986774ed9e4a2a886f543daf4d4bcca438502c`.

Manifest: `manifest.json`, SHA-256 `46a2471092db6ba0642fee3a5668d6e9e216acbda7256fe4e5d7d7b4f326500d`.

The ZIP includes the same TSV/manifest, portable `corpus.jsonl`, independent validation record, and402 WAV (406 entries total). ZIP CRC and every WAV SHA were independently checked. Original284 recordings and their metadata are unchanged; there are no duplicate job IDs or unexpected WAV files.

Source202-phrase table SHA-256: `32dfeb8e373672f3edd347052886aa3e9d80d21fbdb905343ec3389f1e407982`.
Immutable404-job input SHA-256: `21f8c3bf6d7df68a50d6b95f3ce02520f118e6eebd5dbb12aecb59702dcf93cf`.

Please acknowledge downloaded ZIP/table hashes and all402 WAV/typed labels. Corpus receipt is separate from model evaluation/training and APK publication. Any additive model candidate still needs the old48 plus current navigation/radio/contact regressions and automotive negative/truncation controls; do not silently retrain or publish a model merely because this corpus arrived.
