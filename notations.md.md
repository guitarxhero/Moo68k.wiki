Here is a list of notations and definitions not explained in the Programmer's Reference Manual.

## Dn
Register Direct.

This addressing mode specifies that the operand is in one of the data registers.

## An
Register Direct.

This addressing mode specifies that the operand is in one of the address registers.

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

The operand is in a memory location referenced by an effective 
address computed by adding together the contents of the specified address 
register, a second data or address register, and an 8-bit displacement. 
The value in the second register can either be a full long word or a sign- 
extended word value. This is specified by a .W or .L extension after 
the register. If no extension is used, the assembler assumes a word 
value.

Source(s):
- [68k.hax.com](http://68k.hax.com/)