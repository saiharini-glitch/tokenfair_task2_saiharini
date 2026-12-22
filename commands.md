# Commands and Reproduction Notes

Run from the llama.cpp repository in Termux. Replace model paths if yours differ.

## Build
```bash
cmake -B build -DGGML_BUILD_TESTS=OFF
cmake --build build --config Release -j 4
```

## Main benchmark
```bash
./build/bin/llama-bench -m ~/models/qwen2.5-0.5b-instruct-q4_k_m.gguf -p 128 -n 128 -t 1,2,4,6 -r 3 | tee ~/q4_bench.txt
./build/bin/llama-bench -m ~/models/qwen2.5-0.5b-instruct-q8_0.gguf -p 128 -n 128 -t 1,2,4,6 -r 3 | tee ~/q8_bench.txt
```

## TTFT-related prompt processing tests
The recorded files are `ttft_q4.txt` and `ttft_q8.txt`. The reported TTFT values in the report are estimates calculated as prompt token count divided by prompt-evaluation tokens/second; they are not direct end-to-end latency measurements.

## Repeated-run test
The five-run outputs are preserved as:
- `heat_test_new.txt`
- `heat_test_q8_new.txt`

## Verbose runs / memory observations
- `load_q4.txt`
- `load_q8.txt`

The verbose logs do not provide a separately isolated model-load duration. Peak RAM was read from `/proc/<pid>/status` (`VmHWM`) while the process was running.

## Device information
```bash
getprop ro.product.model
getprop ro.build.version.release
getprop ro.hardware
grep MemTotal /proc/meminfo
```

## Important reproducibility note
The exact full command lines for the TTFT, repeated-run, and peak-RAM collection were not retained in the supplied notes. Do not treat the commands above as a complete transcript of every measurement step.
