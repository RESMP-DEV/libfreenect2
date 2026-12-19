<!-- openrabbit:review-template v1 -->
# Review rules for RESMP-DEV/libfreenect2

## What matters

- Review RESMP-DEV/libfreenect2 as the source of truth for the Kinect for Windows v2 driver.
- Preserve RGB, IR, and depth transfer plus RGB/depth registration across the supported USB 3.0, Windows, Linux, and macOS paths.
- For C/C++ changes, check bounds and integer overflow, ownership and lifetime, aliasing, alignment, thread safety, error propagation, compiler guards, and ABI/API compatibility.

## Blocking

- A change to the device protocol, public API, file format, or configuration that breaks supported callers without migrating every affected caller in the same pull request.
- A change to USB, transfer, decoding, registration, or cleanup behavior without a live probe of the implemented interface when practical and a focused failure or edge-case check.

## Accepted

- Firmware updates are documented as missing; do not flag their absence as a regression.

## Severity calibration

- **critical:** Data loss, a credential or private data leaking, a guard bypassed.
- **high:** A contract the repository depends on is broken.
- **medium:** A real gap that does not break the contract: a missing test, a missing co-change.
- **low:** Clarity and maintainability with no behavioral defect.

## Verification

- `./bin/Protonect` passes on the change, with its exit code in the PR body.
- `cmake ..` and `make -j$(nproc)` pass from the build directory after the change.
