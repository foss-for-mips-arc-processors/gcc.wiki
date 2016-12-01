# Custom instructions: what and how

ARC architecture allows users to specify extension instructions. These extension instructions are not macros; the assembler creates encodings for use of these instructions according to the specification by the user.

To create a custom instruction, ones need to make use of the .extInstruction pseudo-op, which also allows the user to choose for a particular instruction syntax, on of:

* Three operand instruction;
* Two operand instruction;
* One operand instruction;
* No operand instruction.

But what is the difference between those ones. To answer this question, we need to check how an extension instruction is encoded:

|Major  | Sub     | Sub     | Sub     | Instruction Usage             |
|Opcode | Opcode1 | Opcode2 | Opcode3 |                               |
|-------|---------|---------|---------|-------------------------------|