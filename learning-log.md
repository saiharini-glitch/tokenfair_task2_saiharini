# Learning Log

## 2026-12-22
- Built and used `llama.cpp` in Termux on a realme 13+ Android device.
- Ran Q4_K_M and Q8_0 benchmarks across 1, 2, 4, and 6 CPU threads.
- Compared prompt processing (`pp128`) and token generation (`tg128`) throughput.
- Collected prompt-evaluation measurements for 20-, 100-, and 300-token prompts and derived approximate TTFT values.
- Recorded peak resident memory for both quantizations.
- Repeated four-thread runs five times to observe run-to-run variation and device warmth.
- Compared one short English and Hindi response and observed weaker Hindi fluency.
- Learned that prompt processing speed, decode speed, memory use, and response quality are separate dimensions; increasing thread count does not always improve decode throughput.
- Limitations noted: no direct temperature telemetry, no separately measured model-load time, and incomplete raw English/Hindi logs.
