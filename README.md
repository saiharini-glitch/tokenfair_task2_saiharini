# TokenFair Task 2 — On-device LLM Benchmark

This repository contains the measurements and analysis for running two Qwen2.5 GGUF quantizations on an Android phone with `llama.cpp`.

## Device
- realme 13+ (RMX5000), Android 16
- `mt6878` hardware identifier
- Termux, CPU inference
- llama.cpp build `feee865ca (13630)`

## Models
- Q4_K_M: 462.96 MiB
- Q8_0: 638.74 MiB

See [REPORT.md](REPORT.md) for the full methodology, results, limitations, and conclusions.

## Repository contents
- `REPORT.md` — benchmark report
- `results/results.csv` — machine-readable benchmark table
- `charts/decode_by_threads.png` — decode throughput by thread count
- `charts/peak_ram.png` — peak RAM comparison
- `logs/` — raw terminal logs (copy the original logs from the phone here)
- `media/screenshots/` — add task screenshots here when available

## Reproducibility
The main benchmark used `llama-bench` with prompt size 128, generation size 128, thread counts 1, 2, 4, and 6, and three repetitions:
`llama-bench -p 128 -n 128 -t 1,2,4,6 -r 3`

Exact commands and notes are in [commands.md](commands.md).

## AI assistance disclosure
ChatGPT was used to help explain commands, organize supplied measurements, calculate derived values, and draft documentation. The benchmark runs were executed by the author on the stated device; reported measurements are based on the terminal outputs supplied for this report.

## Time spent
Approximate hours spent:9 hrs
