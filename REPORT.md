# TokenFair Task 2 — On-device LLM Benchmark Report

## 1. Objective
Benchmark two GGUF quantizations on an Android phone using `llama.cpp`, comparing prompt processing, token generation, thread scaling, memory use, language response quality, and repeated-run behaviour.

## 2. Device and setup

| Item | Recorded setup |
|---|---|
| Device | realme 13+ (RMX5000) |
| Android | 16 |
| SoC / hardware identifier | mt6878 |
| Installed RAM | 7,638,052 kB reported by `/proc/meminfo` (~7.28 GiB) |
| Runtime | Termux |
| Inference backend | CPU |
| llama.cpp build | `feee865ca (13630)` |
| Models | Qwen2.5-0.5B-Instruct GGUF Q4_K_M and Q8_0 files |
| Benchmark | `llama-bench -p 128 -n 128 -t 1,2,4,6 -r 3` |

**Model metadata note:** llama.cpp reported 630.17M parameters and displayed the model family/type as `qwen2 1B`, despite the downloaded filenames and `general.name` identifying Qwen2.5-0.5B-Instruct. The report preserves the observed runtime metadata rather than silently resolving this discrepancy.

## 3. Main benchmark results

Values are mean ± standard deviation from the recorded `llama-bench` summary. `pp128` is prompt processing throughput; `tg128` is token-generation/decode throughput.

| Quantization | Threads | pp128 (tok/s) | tg128 (tok/s) |
|---|---:|---:|---:|
| Q4_K_M | 1 | 31.53 ± 0.05 | 20.28 ± 0.05 |
| Q4_K_M | 2 | 63.08 ± 0.08 | 29.24 ± 0.10 |
| Q4_K_M | 4 | 119.95 ± 1.78 | **31.91 ± 0.08** |
| Q4_K_M | 6 | 110.01 ± 3.70 | 25.35 ± 0.40 |
| Q8_0 | 1 | 84.60 ± 2.93 | 19.99 ± 3.05 |
| Q8_0 | 2 | 190.57 ± 3.20 | **25.60 ± 0.24** |
| Q8_0 | 4 | **337.74 ± 14.97** | 24.35 ± 0.09 |
| Q8_0 | 6 | 254.72 ± 5.81 | 19.66 ± 3.07 |

Q4 achieved its highest decode throughput at four threads (31.91 tokens/s). Q8 achieved its highest decode throughput at two threads (25.60 tokens/s). Increasing the thread count beyond these points reduced decode speed in the observed tests, showing that more CPU threads did not guarantee better generation throughput on this device.

## 4. TTFT estimates and memory

TTFT was estimated as prompt-token count divided by the measured prompt-evaluation throughput. These are **estimates**, not directly measured end-to-end wall-clock time-to-first-token values.

| Model | 20-token prompt | 100-token prompt | 300-token prompt |
|---|---:|---:|---:|
| Q4_K_M | ~0.17 s | ~1.12 s | ~2.61 s |
| Q8_0 | ~0.11 s | ~0.32 s | ~1.81 s |

Peak resident memory recorded through `/proc/<pid>/status` (`VmHWM`):
- Q4_K_M: 752,632 kB ≈ **735.0 MiB**
- Q8_0: 1,099,336 kB ≈ **1,073.6 MiB**

The Q8 model used approximately 339 MiB more peak RAM than Q4. The model file sizes reported by `llama-bench` were 462.96 MiB (Q4) and 638.74 MiB (Q8).

Model loading time was **not separately measured**. The verbose logs report prompt evaluation and total evaluation time, which must not be misrepresented as model loading time.

## 5. Repeated-run / heat observations

Five repeated runs at four threads were recorded:

| Run | Q4 pp128 | Q4 tg128 | Q8 pp128 | Q8 tg128 |
|---:|---:|---:|---:|---:|
| 1 | 102.57 | 24.93 | 296.12 | 19.00 |
| 2 | 122.89 | 32.49 | 327.71 | 24.98 |
| 3 | 122.81 | 30.03 | 355.25 | 23.01 |
| 4 | 122.98 | 27.32 | 340.16 | 25.07 |
| 5 | 92.88 | 29.16 | 336.79 | 23.64 |
| **Mean** | **112.83** | **28.79** | **331.21** | **23.14** |

The phone was described as only slightly warm. No direct temperature or CPU-frequency telemetry was collected, so these observations do not establish whether thermal throttling occurred. Variation between runs may also reflect device state and measurement noise.

## 6. English and Hindi response check

A short instruction asking the model to produce a polite sentence requesting an extension was tested in English and Hindi using Q4 with four threads and a 50-token generation limit.

| Language | Observed output | Prompt speed | Generation speed |
|---|---|---:|---:|
| English | “Please extend the homework due tomorrow.” | 109.6 tok/s | 17.2 tok/s |
| Hindi | “आप शिक्षक ताकि आपका समय में आदमी पूरा करूँगा।” | 121.8 tok/s | 18.6 tok/s |

The Hindi output was grammatically poor, while the English output was understandable but not especially natural. These are single-prompt qualitative checks, not a statistically representative language evaluation. The raw English/Hindi output files were not successfully preserved; the outputs and speeds above were transcribed from the recorded test results.

## 7. Findings and limitations

- Q4_K_M provided the best observed decode throughput and lower peak memory use.
- Q8_0 processed prompts faster in the four-thread benchmark but generated tokens more slowly than Q4 at its best thread setting.
- Four threads were not optimal for Q8 decode; two threads gave the best observed Q8 generation speed.
- Q8 peak RAM exceeded 1 GiB, compared with about 735 MiB for Q4.
- The Hindi sample showed a quality problem despite slightly higher measured throughput.
- TTFT values are estimates derived from prompt throughput, not direct latency measurements.
- Loading time was not separately measured.
- Temperature, CPU frequency, ambient temperature, and free storage were not recorded.
- English/Hindi raw output logs were not preserved.
- Runtime model metadata reported 630.17M parameters / `qwen2 1B`, inconsistent with the 0.5B model filename/name; this needs verification before making claims about exact parameter count.

## 8. Conclusion
On this realme 13+ CPU setup, Q4_K_M was the more practical choice for interactive generation: it delivered higher decode throughput and used substantially less peak RAM. Q8_0 offered higher prompt-processing throughput in some configurations but required more memory and did not improve decode speed. Thread tuning mattered: four threads worked best for Q4 decode, while two threads worked best for Q8 decode. The language check also indicates that throughput alone does not guarantee good output quality, especially for the tested Hindi prompt.
