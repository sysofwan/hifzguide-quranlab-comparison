# HifzGuide × Quran-Lab comparison results

These are the results of two screens that the [HifzGuide](https://github.com/sysofwan/HifzGuide) project ran
in 2026 using Quran-Lab material. The material lives here, apart from HifzGuide, because it is licensed differently.

**Licence:** everything in this repository is distributed under the Quran-Lab No-Profit License, Version 1.3
(NPL-1.3). The full text is in [`LICENSE`](LICENSE). It is *not* covered by HifzGuide's AGPL-3.0 licence.
HifzGuide is not affiliated with, endorsed by, or sponsored by Quran-Lab.

| Folder | What it is | HifzGuide issue |
|---|---|---|
| [`zipformer-screen/`](zipformer-screen/) | The automated screen of `Quran-Lab/zipformer_p-arabic-v3.2` against the Muaalem base teacher, HifzGuide's round-2 candidate (`r2_candidate_ema`) and C95 (the student shipped in HifzGuide assets release v1.0.6). It holds the results page (`comparison.md`) and its summary report (`report.json`). The verdict was PRIOR. | [#245](https://github.com/sysofwan/HifzGuide/issues/245) |
| [`fastconformer-card-line/`](fastconformer-card-line/) | A sanity line from the NVIDIA FastConformer screen: CTC word error on 200 clips of `Quran-Lab/quranic-asr-benchmark`'s `everyayah_heldout` source. No HifzGuide model was scored in it. | [#267](https://github.com/sysofwan/HifzGuide/issues/267) |

## Models (NPL-1.3)

NPL-1.3 §15 requires every model HifzGuide developed that was compared using Quran-Lab material to be
available to everyone, free of charge, under NPL-1.3. They are published here as downloads in the
[`models-v1` release](https://github.com/sysofwan/hifzguide-quranlab-comparison/releases/tag/models-v1).
Each zip is a self-contained PyTorch folder (`transformers`, `trust_remote_code=True`) with its own
`LICENSE` (NPL-1.3), `NOTICE.md` and card.

| Download | Model | Why it is here | Checkpoint sha256 |
|---|---|---|---|
| `hifzguide-c95.zip` | C95, HifzGuide's shipped model in assets release v1.0.6 (withdrawn 2026-11-28) | scored in the zipformer screen | `8490b63d…8839cd6` |
| `hifzguide-r2_candidate_ema.zip` | the round-2 candidate's averaged weights | scored in the zipformer screen | `89352371…32dbea58` |
| `hifzguide-mini-v2.zip` | round 3, the model in HifzGuide assets release v1.0.7 (PyTorch weights) | trained starting from `r2_candidate_ema` | `1193e211…24ed4a9` |

The muaalem base teacher also appears in the screen. It is not HifzGuide's model, so it is not published here.

**Results, not outputs.** Per-clip decodes, transcripts and other model outputs are deliberately not included.

**Provenance.** The files are copied unchanged from HifzGuide commit
[`d2585d8a`](https://github.com/sysofwan/HifzGuide/tree/d2585d8a90ea664087228e8299767a992e36c0a2). In HifzGuide they were
`docs/zipformer-comparison.md`, `tools/tadabur/zipformer_screen/report.json` and
`tools/tadabur/fastconformer_screen/card_line.json`. The code that produced them was removed from HifzGuide
after that commit and is still in its git history. `comparison.md`'s header names a generator module that no
longer exists on HifzGuide's main branch.

**No further comparisons.** HifzGuide no longer evaluates, benchmarks, ranks or compares its models using
Quran-Lab models, data or outputs. No result here will be added to or updated.
