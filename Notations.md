Here is a list of notations and definitions briefly explained in the Programmer's Reference Manual, page 3-2.

Rn denotes either a data or address register.

## `<ea>`
Effective Address.

Determines the addressing mode in many situations.

## Dn
Register Direct.

This addressing mode specifies that the operand is in one of the data registers.

## An
Register Direct.

This addressing mode specifies that the operand is in one of the address registers.

## Xn
Index Register.

## (An)
Register Indirect.

The operand is in a memory location which is specified by the given address register.

## (An)+
Register Indirect.

The operand is in a memory location which is specified by the given address register. After the operand is fetched, the address in the specified register is incremented by the length of the operand (typically 1, 2, or 4).

## -(An)
Register Indirect

The operand is in a memory location which is specified by the given address register. Before the operand is fetched, the  address in the specified register is decremented by the length of the operand (typically 1, 2, or 4).

## (d16, An)
Register Indirect

The operand is in a memory location referenced by an effective 
address computed by adding the contents of the specified address 
register and a 16-bit displacement.

## (d8, An, Xn)
Register Indirect with Index

This addressing mode requires one word of extension.

The operand is in a memory location referenced by an effective address computed by adding together the contents of the specified address register, a second data or address register, and an 8-bit displacement.

The value in the second register can either be a full long word or a sign-extended word value. This is specified by a .W or .L extension after the register. If no extension is used, the assembler assumes a word value.

## (xxx).W and (xxx).L
Absolute

This addressing mode requires one word of extension.

The operand is in a memory location specified by the given address. This mode is specified when an address is followed by 
a .W extension. When an extension is not specified, the assembler assumes the short address mode is requested.

If the .W extension is not provided and the number is a mathematical expression containing a relative label (i.e. a procedure or function name or local label within the code) the assembler assumes an implied PC-relative addressing mode should be used

## `#`
Immediate

This addressing mode requires either one or two words of extension depending on the size of the operation.

Byte Operation -- operand is low order byte of extension word

Word Operation -- operand is extension word

Long Word Operation -- operand is in the two extension words, high order 16-bits are in the first extension word, low order 16 bits are in the second extension word.

## d16(PC)
Program Counter.

This addressing mode requires one word of extension. The operand is in a memory location computed by adding a 16-bit  displacement to the current value of the program counter. Note that there are two forms: explicit and implied. If an 
addressing mode consists of a mathematical expression which contains a relative label (i.e. a procedure or function name 
or a local label) the assembler assumes that a PC-relative mode is desired. If this is not the case, adding a .W or .L extension will force it to use an absolute address.

## d8(PC, Xn)
Program Counter with Index.

This addressing mode requires one word of extension.

The operand is in a memory location referenced by an effective address computed by adding together the contents of the program counter, a second data or address register, and an 8-bit displacement. The value in the second register can either be a full long word or a sign-extended word value. This is specified by a .W or .L extension after the register. If no extension is used, the assembler assumes a word value.

Source:
- [68k.hax.com](http://68k.hax.com/)

Note:
- Some of the notations were modified to reflect the Programmer's Reference Manual more properly.