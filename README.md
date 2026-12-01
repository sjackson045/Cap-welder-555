# 555 Variable Monostable Latch (1 ms – 100 ms) — Rev 1.2

## Changes in Rev 1.2 (Zero Errors, Zero Warnings)
- **Fixed `[unconnected_wire_endpoint]`:** Terminated the `OUT` wire from `U1` Pin 3 directly at the `OUT` net label instead of extending 100 mils past it.
- **Fixed `[lib_symbol_mismatch]` (20 warnings):** Included a project-local symbol library (`555_variable_latch.kicad_sym`) and `sym-lib-table` so all embedded symbols match their source library definitions 100%.

## Timing Calculation
T = 1.1 * (R1 + RV1) * C1
- R1 = 910 Ω, RV1 = 100 kΩ, C1 = 1 µF => ~1.0 ms to ~111 ms.
