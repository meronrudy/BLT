# BLT

BLT materializes hybrid block traces into MAIR artifacts.

It provides:
- a real `qwen_hybrid_hf` replay backend for the pinned `Qwen/Qwen3.5-2B` profile
- deterministic mock Qwen3.5-style hybrid traces for CI-safe fixture coverage
- BLT artifact writers for MAIR
- grouped CLT bundle generation
- topology sketch summaries

## Editable install
The supported local development path is:

```bash
python -m pip install -e '/Volumes/128/MAIR[dev]' -e '/Volumes/128/BLT[dev]'
```

For the real replay backend, also install:

```bash
python -m pip install -e '/Volumes/128/BLT[model]'
```

`qwen_hybrid_hf` requires a native `qwen3_5` runtime, not a structural surrogate.
BLT now performs a strict preflight against the real `Qwen/Qwen3.5-2B` checkpoint before tokenizer or model load and requires:
- `AutoConfig.from_pretrained("Qwen/Qwen3.5-2B")`
- `model_type == "qwen3_5"`
- auto-factory resolution to `transformers.models.qwen3_5.modeling_qwen3_5.Qwen3_5ForConditionalGeneration`

Anything that would drift to `qwen3_next` fails closed before replay.

Validated runtime note:
- the documented public rerun succeeded from `/Volumes/2.5SSDDD128/mechlab-qwen35-native`
- on the validated `16 GiB` arm64/MPS host, `device:auto` failed before artifact emission and the successful public rerun used the CPU override profile recorded in `/Volumes/128/hybridTDA/docs/qwen35-validation-report.md`

## Repo hygiene
- generated caches and local build outputs are disposable and should not be committed
- the standalone `/Volumes/128/BLT` repo and the nested `/Volumes/128/hybridTDA/BLT` repo are not auto-synced
- this cleanup pass does not settle the tracked `src/*.egg-info` policy

## Built-in profile
- `configs/qwen3.5-2b.profile.json`: pinned first real hybrid replay target

## Backend modes
- `mock`: deterministic fixture backend for CI and explicit local smoke runs
- `qwen_hybrid_hf`: real Hugging Face replay backend for the pinned Qwen profile

CLI:
- `blt-run-trace`
- `blt-fit-grouped-clt`
- `blt-run-analysis`
