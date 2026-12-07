# oba64 (x64 opcode bounds auditor)

a simple scanner written in x86_64 assembly for windows that checks executable code in memory byte by byte to spot inline hooks, jumps outside code bounds, and software breakpoints without using `kernel32.dll`.

## how it works

oba64 scans the code block between `_START` and `_END` to detect:
- **near/short/indirect jumps (`0xE9`, `0xEB`, `0xFF`):** verifies if jump targets stay within valid code bounds.
- **software breakpoints (`0xCC`):** detects `int3` instructions.

it exits using a direct `SYSCALL` to `NtTerminateProcess` (`0x2C`), returning `0` if clean or `255` if a hook or out-of-bounds jump is found.

## build and run

```bash
nasm -f win64 x64-oba.asm -o oba64.obj
ld -e _START oba64.obj -o oba64.exe
oba64.exe
echo %ERRORLEVEL%
```

## integration

- **inputs:** start address in `RSI`, end address in `RDX`.
- **output:** result in `R8` (`0` clean, `255` hooked).
- **modified registers:** `RAX`, `RBX`, `RCX`, `RDX`, `R8`, `R9`, `R10`.
