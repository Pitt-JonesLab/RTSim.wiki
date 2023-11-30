# Building RTSim

TODO

# Running RTSim

## Trace Format (9/14)

The format for every trace line in RTSim is as follows:

[[Cycle](#cycle)] [[Opcode](#opcode)] [[Address1](#address1)] [[Opcode2](#opcode2)] [[Address2](#address2)] [[Data...](#data)] [[Thread](#thread)]

### Cycle

The issue cycle of the operation.

### Opcode

The opcode determines what base operation the trace line represents. The following values are valid opcodes:

- R (Read)
- W (Write)
- P (PIM)
- T (Transverse Write)
- S (Shift)

### Address1

The address is a 64 bit hex value representing the main address of the operation. In general, addresses are by row. It is interpreted differently depending on the opcode.

- R: Read address
- W: Write address
- P: Base transverse read address, row clone source address
- T: Write address
- S: Shift address

### Opcode2

Opcode2 gives some additional information to the P, T, and S opcodes:

- P: AND, OR, XOR, RC (RowClone)
- T: Write direction, write length
- S: Shift direction, shift length

### Address2

Address2 represents the secondary address for P operations:

- P: RowClone or PIM destination

### Data

The expected data for the operation. In the case of reads and writes, this is a single 512 bit hex value denoting the read or write data respectively. For transverse read operations, the data is [Trd] values that denote the values in each row. 

### Thread

The thread id of the instruction. This value does not currently have a purpose.

## Configuration File Format

TODO

## RTSim Usage

TODO