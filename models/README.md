# Sanuqriuka (سنقرئك): the checkers' models

The models the Sanuqriuka app (Quran Hifz before) downloads for its second checker. The app picks one by a speed
test on the device; it can be changed in the app's settings.

| File | Size | SHA-256 |
|---|---|---|
| `muaalem_int8.onnx` (full, 24 layers) | 649,612,933 bytes | `551ef0cdbac6cdf23859c70570e1f1e00ab2ad6dac90dc3d84af56ba3d50463a` |
| `muaalem_small_int8.onnx` (small, 12 layers, for slow phones) | 356,388,833 bytes | `d67e0df6679b24a31cce8b983acc43bd6af3c661fbee1a24ed836254ab026d92` |

The files are in this repository's [release v1](https://github.com/MashhorSoftware/sanuqriuka/releases/tag/v1).

Both come from [Quran Muaalem](https://github.com/obadx/quran-muaalem) by obadx
([obadx/muaalem-model-v3_2](https://huggingface.co/obadx/muaalem-model-v3_2)), under the
Quran Muaalem License (QML) 1.0: see [LICENSE](LICENSE) and [NOTICE](NOTICE), which says
what was changed.

> هذا المعلّم القرآني نموذج ذكاء اصطناعي قد يخطئ؛ فهو للإعانة فقط ولا يُعتمد عليه، وليس بديلاً
> عن معلّمٍ مُتقِنٍ مُجاز؛ لأنّ القرآن لا يُؤخذ إلا بالمشافهة.
>
> This Quranic Teacher is an artificial-intelligence model that may make mistakes. It is
> intended for assistance only and must not be relied upon. It is not a replacement for a
> proficient, authorized teacher, because the Quran is only received through oral
> transmission (mushafahah).
