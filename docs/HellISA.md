# Hell ISA

This document describes the HellVM byte-code structure. The HellVM is a stack-based virtual machine that is made on two stacks referred to as Data Stack and Return Stack.

## Basic structure

Most instructions in the HellVM byte-code are one-byte (8 bits). However, an instruction may be followed by extension byte and/or 1, 2 or 4 bytes of immediate value.
There is (for now) one exceptional instruction that may be followed by immediate 8 bytes. There are also two prefixes EXT and RET, but the EXT prefix is not used for any
encoding as for this version of byte-code. This means that the shortest possible encoding is exactly 1 byte, when the longest is 11 bytes.

| PREFIX |  OPCODE  | E? |          DD?          |
|--------|----------|----|-----------------------|
|  RET?  | EDDZOOOO | EB | DB1 | DB2 | DB3 | DB4 |

'RET?' means optional RET prefix. 'EB' (Extension Byte) is present if the 'E' bit in opcode is set. The 'DD' is described in table bellow.
Also, in opcode, bits marked as 'O' means Operation Number and 'Z' makes the operation conditional (if Zero on stack).

| DD |     Description    |                        Notes                       |
|----|--------------------|----------------------------------------------------|
| 00 | No immediate bytes | 8 immediate bytes for PUSH and INSERT instructions |
| 01 | 1 immediate byte   |                                                    |
| 10 | 2 immediate bytes  |                                                    |
| 11 | 4 immediate bytes  |                                                    |

## Opcode interpretation

Every fetch moves the PC (Program Counter).

1. Fetch the first byte.
2. If the byte is RET (0b00001111) fetch next byte, and set execution context of the following opcode to the Return Stack.
3. If bit E (Extension bit) is set, fetch the next byte as EB (Extension Byte).
4. If bits DD are non-zero, fetch immediate bytes or if DD=0b00 and instruction is PUSH or INS then fetch 8 immediate bytes.
5. If bit Z (Conditional Zero) is set, pop the top of Data Stack, if the popped value is not zero then:
   - if the instruction is NBRK go to 6.
   - reset execution context
   - abandon the execution
6. Load data.
7. Perform operation.
8. Store data.
9. Reset execution context.
10. Repeat or halt.

## Descriptions, encoding and interpretation

### HALT

Stops the execution loop and reports to the supervisor. It is not affected by RET prefix.

| Encoding | Hella | Notes |
|----------|-------|-------|
| 000?0000 | HALT  |       |

### TRAP

Stops the execution loop and reports to the supervisor in trap mode.
The immediate data along with stack data identified by EB are passed to the supervisor as trap arguments.

| Encoding        | Hella        | Notes |
|-----------------|--------------|-------|
| 0DD?0000 IMM    | TRAP $IMM    |       |
| 1DD?0000 EB IMM | TRAP E, $IMM |       |

### PUSH

Pushes the immediate value onto stack.

| Encoding       | Hella        | Notes |
|----------------|--------------|-------|
| 000?0000 IMM64 | PUSH $IMM64  |       |
| 0DD?0000 IMM   | PUSH $IMM    |       |

### INS

Inserts the immediate value into stack at the place marked by EB.

| Encoding          | Hella         | Notes |
|-------------------|---------------|-------|
| 100?0000 EB IMM64 | INS E, $IMM64 |       |
| 1DD?0000 EB IMM   | INS E, $IMM   |       |

### DUP

Duplicates the top value on stack.

| Encoding | Hella | Notes |
|----------|-------|-------|
| 000?0010 | DUP   |       |

### GET

Copies the value marked by EB and pushes it onto stack.

| Encoding    | Hella | Notes |
|-------------|-------|-------|
| 100?0010 EB | GET E |       |

### LD

Loads data from memory via MMU callback using the immediate data as memory address.

| Encoding        | Hella      | Notes                   |
|-----------------|------------|-------------------------|
| 0DD?0010 IMM    | LD $IMM    | Pushes data onto stack  |
| 1DD?0010 EB IMM | LD E, $IMM | Inserts data into stack |

### SWAP

Swaps two topmost values on stack.

| Encoding | Hella | Notes |
|----------|-------|-------|
| 000?0011 | SWAP  |       |

### ROT

Pops a value from stack and inserts it at the place marked by EB.

| Encoding    | Hella | Notes |
|-------------|-------|-------|
| 100?0011 EB | ROT E |       |

### ST

Stores data to memory via MMU callback using the immediate data as memory address.

| Encoding        | Hella      | Notes                    |
|-----------------|------------|--------------------------|
| 0DD?0011 IMM    | ST $IMM    | Pops value from stack    |
| 1DD?0011 EB IMM | ST E, $IMM | Deletes value from stack |

### DROP

Pops and ignores a value from stack.

| Encoding | Hella | Notes |
|----------|-------|-------|
| 000?0100 | DROP  |       |

### DEL

Deletes the value marked by EB from stack.

| Encoding    | Hella | Notes |
|-------------|-------|-------|
| 100?0100 EB | DEL E |       |

### XCH

Exchanges data between stack and memory via MMU callback using the immediate data as memory address.

| Encoding        | Hella       | Notes                    |
|-----------------|-------------|--------------------------|
| 0DD?0100 IMM    | XCH $IMM    | Uses the top of stack    |
| 1DD?0100 EB IMM | XCH E, $IMM | Uses the EB marked value |

### ADD

Adds two values.

| Encoding        | Hella       | Notes                                           |
|-----------------|-------------|-------------------------------------------------|
| 000?0101        | ADD         | Uses two topmost values                         |
| 100?0101 EB     | ADD E       | Uses the top and EB marked values, saves on top |
| 0DD?0101 IMM    | ADD $IMM    | Uses the top and immediate value                |
| 1DD?0101 EB IMM | ADD E, $IMM | Uses the EB marked and immediate value          |

### SUB

Subtracts two values.

| Encoding        | Hella       | Notes                                           |
|-----------------|-------------|-------------------------------------------------|
| 000?0110        | SUB         | Uses two topmost values                         |
| 100?0110 EB     | SUB E       | Uses the top and EB marked values, saves on top |
| 0DD?0110 IMM    | SUB $IMM    | Uses the top and immediate value                |
| 1DD?0110 EB IMM | SUB E, $IMM | Uses the EB marked and immediate value          |

### MUL

Multiplies two values.

| Encoding        | Hella       | Notes                                           |
|-----------------|-------------|-------------------------------------------------|
| 000?0111        | MUL         | Uses two topmost values                         |
| 100?0111 EB     | MUL E       | Uses the top and EB marked values, saves on top |
| 0DD?0111 IMM    | MUL $IMM    | Uses the top and immediate value                |
| 1DD?0111 EB IMM | MUL E, $IMM | Uses the EB marked and immediate value          |

### DIV

Divides two values. This instruction leaves both quotient and remainder. If it's needed the remainder is inserted after the quotient.

| Encoding        | Hella       | Notes                                           |
|-----------------|-------------|-------------------------------------------------|
| 000?1000        | DIV         | Uses two topmost values                         |
| 100?1000 EB     | DIV E       | Uses the top and EB marked values, saves on top |
| 0DD?1000 IMM    | DIV $IMM    | Uses the top and immediate value                |
| 1DD?1000 EB IMM | DIV E, $IMM | Uses the EB marked and immediate value          |

### AND

Performs binary AND operation.

| Encoding        | Hella       | Notes                                           |
|-----------------|-------------|-------------------------------------------------|
| 000?1001        | AND         | Uses two topmost values                         |
| 100?1001 EB     | AND E       | Uses the top and EB marked values, saves on top |
| 0DD?1001 IMM    | AND $IMM    | Uses the top and immediate value                |
| 1DD?1001 EB IMM | AND E, $IMM | Uses the EB marked and immediate value          |

### OR

Performs binary OR operation.

| Encoding        | Hella      | Notes                                           |
|-----------------|------------|-------------------------------------------------|
| 000?1010        | OR         | Uses two topmost values                         |
| 100?1010 EB     | OR E       | Uses the top and EB marked values, saves on top |
| 0DD?1010 IMM    | OR $IMM    | Uses the top and immediate value                |
| 1DD?1010 EB IMM | OR E, $IMM | Uses the EB marked and immediate value          |

### XOR

Performs binary XOR operation.

| Encoding        | Hella       | Notes                                           |
|-----------------|-------------|-------------------------------------------------|
| 000?1011        | XOR         | Uses two topmost values                         |
| 100?1011 EB     | XOR E       | Uses the top and EB marked values, saves on top |
| 0DD?1011 IMM    | XOR $IMM    | Uses the top and immediate value                |
| 1DD?1011 EB IMM | XOR E, $IMM | Uses the EB marked and immediate value          |

### BRK

Jumps to the given address.

| Encoding        | Hella       | Notes                                           |
|-----------------|-------------|-------------------------------------------------|
| 000?1100        | BRK         | Uses the topmost value                          |
| 100?1100 EB     | BRK E       | Uses EB marked value                            |
| 0DD?1100 IMM    | BRK $IMM    | Uses the immediate value                        |
| 1DD?1100 EB IMM | BRK E, $IMM | Uses sum of the EB marked and immediate value   |

### NBRK

Performs a conditional jump to the given address.

| Z | TOP | Jump happens? |
|---|-----|---------------|
| 0 |  0  | No            |
| 0 |  +  | No            |
| 0 |  -  | Yes           |
| 1 |  0  | No            |
| 1 |  +  | Yes           |
| 1 |  -  | Yes           |

| Encoding        | Hella        | Notes                                           |
|-----------------|--------------|-------------------------------------------------|
| 000?1101        | NBRK         | Uses the topmost value                          |
| 100?1101 EB     | NBRK E       | Uses EB marked value                            |
| 0DD?1101 IMM    | NBRK $IMM    | Uses the immediate value                        |
| 1DD?1101 EB IMM | NBRK E, $IMM | Uses sum of the EB marked and immediate value   |

### CALL

Stores the return address on the Return Stack and jumps to the given address.

| Encoding        | Hella        | Notes                                           |
|-----------------|--------------|-------------------------------------------------|
| 000?1110        | CALL         | Uses the topmost value                          |
| 100?1110 EB     | CALL E       | Uses EB marked value                            |
| 0DD?1110 IMM    | CALL $IMM    | Uses the immediate value                        |
| 1DD?1110 EB IMM | CALL E, $IMM | Uses sum of the EB marked and immediate value   |

### MOVE

Deletes the EB marked value from stack and pushes it on tom of the other stack.

| Encoding    | Hella  | Notes |
|-------------|--------|-------|
| 100?1111 EB | MOVE E |       |

### JMP

Performs an absolute addressed jump.

| Encoding        | Hella       | Notes                                   |
|-----------------|-------------|-----------------------------------------|
| 0DD?1111 IMM    | JMP $IMM    |                                         |
| 1DD?1111 EB IMM | JMP E, $IMM | Adds the EB marked value with immediate |

## Operation Numbers table

| OOOO | BASE | +EXT | DATA | DATAEXT |
|------|------|------|------|---------|
| 0000 | HALT |      | TRAP | TRAP    |
| 0001 | PUSH | INS  | PUSH | INS     |
| 0010 | DUP  | GET  | LD   | LD      |
| 0011 | SWAP | ROT  | ST   | ST      |
| 0100 | DROP | DEL  | XCH  | XCH     |
| 0101 | ADD  | ADD  | ADD  | ADD     |
| 0110 | SUB  | SUB  | SUB  | SUB     |
| 0111 | MUL  | MUL  | MUL  | MUL     |
| 1000 | DIV  | DIV  | DIV  | DIV     |
| 1001 | AND  | AND  | AND  | AND     |
| 1010 | OR   | OR   | OR   | OR      |
| 1011 | XOR  | XOR  | XOR  | XOR     |
| 1100 | BRK  | BRK  | BRK  | BRK     |
| 1101 | NBRK | NBRK | NBRK | NBRK    |
| 1110 | CALL | CALL | CALL | CALL    |
| 1111 |      | MOVE | JMP  | JMP     |

## The future

1. When needed there may appear the third stack: Floating Stack, with the prefix FLT=0b00011111
2. There may be a few more instructions encoded with EXT=0b10000000 prefix
 - LSH, RSH - the left and right shift
 - GETPC - pushes the PC onto stack
 - GETSP - pushes the SP onto stack
3. Recognize EXT1=0b10000000 and EXT2=0b10010000 as different prefixes, or actually pass the Z bit to the extended instruction?

