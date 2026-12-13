# Findings from rebuilding DaD source files.

## Fps may cause desync

I will add new "parts" each time a new section of the files has been rebuilt.

[Part 1](HIGHFPS-CORRECTION-POTENTIAL-ISSUES.md)

[Part 2](CONTINUATION-OF-HIGH-FPS-CORRECTIONISSUES.md)

[Part 3](CONTINUATION-OF-THE-CONTINUATION-FPSCORRECTION.md)

# Overall reconstruction progress

| Area | Covered | Identified | Coverage |
|---|---:|---:|---:|
| Blueprint class recovery | 2,713 | 2,817 | **96.3%** |
| Blueprint functions decoded | 10,857 | Unknown total | - |
| Blueprint instructions decoded | 133,441 | Unknown total | - |
| Native function declarations recovered | 9,054 | Unknown total | - |
| Native functions with source-line information | 5,760 | 9,054 | **63.6%** |
| Native C++ function behaviour reconstructed | 240 | 5,274 identified `.cpp` functions | **4.55%** |

## Individual Systems

| System | Reconstructed | Coverage |
|---|---:|---|
| Music subsystem | 69 / 69 | **100%** |
| BeatWarping component | 41 / 80 | **51.3%** |
| Combat function library | 16 / 85 | **18.8%** |
| Base character class | 4 / 50 | **8%** |
| **Overall native reconstruction** | **240 / 5,274** | **4.55%** |
