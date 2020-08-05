Welcome to the 711cc wiki!

## Reference

- x86-64
  - [System V ABI](https://uclibc.org/docs/psABI-x86_64.pdf)
  - [Intel64 Manual](https://software.intel.com/sites/default/files/managed/a4/60/325383-sdm-vol-2abcd.pdf)
- RISC-V
  - [ISA Specification](https://riscv.org/specifications/)

## RISC-V
### Registers

| Register | ABI Name | Description                        | Saver  |
| -------- | -------- | ---------------------------------- | ------ |
| x0       | zero     | hardwired zero                     | -      |
| x1       | ra       | return address                     | Caller |
| x2       | sp       | stack pointer                      | Callee |
| x3       | gp       | global pointer                     | -      |
| x4       | tp       | thread pointer                     | -      |
| x5-7     | t0-2     | temporary registers                | Caller |
| x8       | s0 / fp  | saved register / frame pointer     | Callee |
| x9       | s1	saved | register                           | Callee |
| x10-11   | a0-1     | function arguments / return values | Caller |
| x12-17   | a2-7     | function arguments                 | Caller |
| x18-27   | s2-11    | saved registers                    | Callee |
| x28-31   | t3-6     | temporary registers                | Caller |
