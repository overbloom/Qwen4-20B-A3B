# Qwen4-20B-A3B — GGUF (unofficial, experimental)

> **Unofficial derivative.** Not affiliated with, endorsed by, or released by the Qwen team / Alibaba.
> Derived from `Qwen/Qwen4-35B-A3B` through the quantized source `ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF` (IQ3_XXS).
> **Requires a recent `llama.cpp` build with `qwen4exp` architecture support.**
> This is a pruned variant, not a new base model. Measured quality is slightly below the 35B source.

**Weights and full model card:** https://huggingface.co/overbloom/Qwen4-20B-A3B-GGUF
**Sibling model:** Qwen4-24B-A3B — [weights](https://huggingface.co/overbloom/Qwen4-24B-A3B-GGUF) · [GitHub](https://github.com/overbloom/Qwen4-24B-A3B)

The GGUF weights stay on Hugging Face. This repository holds documentation and links only.

## At a glance

| | |
|---|---|
| Base model | [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) (Apache-2.0) |
| Quantized source | [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) (IQ3_XXS) |
| Method | Balanced expert pruning to the top-128 of 256 experts per layer by routing popularity |
| Architecture | `qwen4exp`, 41 layers, 128 experts/layer, top-8 routing, 2,048 hidden size, 1,048,576 max context |
| Quantization | gate/up `Q3_K_S`, down `Q4_K`, router `F16`; all other tensors copied from source |
| Parameters | 19.38B transformer + 20.48B shared engram = 39.86B stored; ~3B active per token |
| Main shard | 10.74 GB |
| Context | 262,144 tokens validated locally (needle 3/3 at ~248k) |
| License | Apache-2.0 (inherited) |

"20B" refers to the transformer shard. Hugging Face shows ~40B stored parameters because it counts the 20.48B shared engram shard too; only about 3B parameters are active per token.

## Quickstart

Download the weights from Hugging Face, then run `llama-server` from the folder containing both shards:

```bash
# Both GGUF shards are required; keep them in the same directory.
hf download overbloom/Qwen4-20B-A3B-GGUF --local-dir Qwen4-20B-A3B
llama-server -m Qwen4-20B-A3B/Qwen4-20B-A3B-00001-of-00002.gguf -c 32768 --host 127.0.0.1 --port 8080
```

Local 262,144-token runs used Flash Attention on, `q4_0` KV cache, `-ub 2048`, `--fit on --fit-target 512`, `--cache-ram 4096`, and speculative decoding/MTP disabled. Larger contexts need enough combined VRAM/RAM. GGUF sampling defaults: `temperature 1.0`, `top_p 0.95`, `top_k 20`.

Full evaluation details, benchmark notes and limitations are in the [Hugging Face model card](https://huggingface.co/overbloom/Qwen4-20B-A3B-GGUF).

## Files

Both shards are required; keep them together with the same prefix so `llama.cpp` loads both splits automatically.

| File | Size | SHA-256 |
|---|---:|---|
| `Qwen4-20B-A3B-00001-of-00002.gguf` | 10,735,960,352 bytes (10.00 GiB) | `C486C4528BE1BE93D9367197591594D77052EC33F23589C6A3CDFB775DB10F2C` |
| `Qwen4-20B-A3B-00002-of-00002.gguf` | 21,760,487,616 bytes (20.27 GiB) | `537FAC733DD303202D4D13E517FD27EB0726B4E6452A45AE6540FA5DB067BA0E` |

Checksums are also in [`SHA256SUMS.txt`](SHA256SUMS.txt). The weights themselves are hosted on Hugging Face, not in this repository.

## Notes and limitations

- **Local-only evaluation:** no official Qwen/ISTA-DASLab/leaderboard suite was run on this derivative; quality is slightly below the 35B source.
- **Pruning bias:** the routing corpus was code + Italian prose; tasks and languages outside that distribution are more likely to degrade.
- **Tool calling:** a single smoke test passed with `ub 2048`; a deeper multi-prompt battery at 262k was weak (1–2/5).
- **Cosmetic metadata leftovers:** inherited fields `general.name`, `general.basename`, `general.size_label` and `general.tags` were left untouched to preserve exact hashes. The shard actually contains 128 experts/layer.
- **Text-only:** this release is a text-only GGUF; no `mmproj`/vision projector is included.

## Repository contents

```text
README.md
LICENSE
NOTICE
SHA256SUMS.txt
.gitignore
```

The two GGUF shards, the full model card and evaluation details live on Hugging Face: https://huggingface.co/overbloom/Qwen4-20B-A3B-GGUF

## Attribution and license

- Base model: **Qwen/Qwen4-35B-A3B** — Qwen team, Alibaba Group (Apache-2.0).
- Source quantized weights: **ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF** — ISTA-DASLab.
- Pruning, requantization, shard packaging and evaluation: repository uploader.

Released under the **Apache License 2.0** (see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE)). Provided "as is", without warranties or conditions of any kind.
