# LEGv7 Pinky instructieset

De LEGv7 Pinlky instructieset is een kleine subset van de ARMv7 16-bit Thumb instructieset. Programma's geschreven in LEGv7 Pinky kunnen geassembleerd worden in de STM32Cube IDE met de daarin aanwezige [GNU assembler](https://sourceware.org/binutils/docs-2.38/as.pdf) en uitgevoerd worden op een STM32.

## Registers

Alleen de registers R0 t/m R7 en SP, LR, PC en CPSR zijn bruikbaar in de ARMv7 16-bit Thumb instructieset. Regsisters R8 t/m R12 kunnen dus niet gebruikt worden. De encoding van de ARMv7 16-bit Thumb instructieset kun je vinden op p. 129 van de Arm v7-M Architecture Reference Manual: [https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#page=129](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#page=129).

De LEGv7 Pinlky instructieset bevat de volgende instructiegroepen:

## Rekenkundige berekeningen

- ADD
  
     - `ADDS <Rd>,<Rn>,<Rm>` [Add (register)](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABHBCEE)
  
     - `ADDS <Rd>,<Rn>,#<imm3>` [Add (3-bit immediate)](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABIACEB)
  
     - `ADDS <Rdn>,#<imm8>` [Add (8-bit immediate)](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABIACEB)
  
     - `ADCS <Rdn>,<Rm>` [Add with Carry](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABCHAGB)

- SUB
  
     - `SUBS <Rd>,<Rn>,<Rm>` [Subtract (register)](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABFGCAF)
  
     - `SUBS <Rd>,<Rn>,#<imm3>` [Subtract (3-bit immediate)](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABEDJGF)
  
     - `SUBS <Rdn>,#<imm8>` [Subtract (8-bit immediate)](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABEDJGF)
  
     - `SBCS <Rdn>,<Rm>` [Subtract with Carry](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABHECCA)

## Logische bewerkingen

- `ANDS <Rdn>,<Rm>` [Bitwise AND](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.Chddbdhf)

- `ORRS <Rdn>,<Rm>` [Bitwise OR](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABCDIJJ)

- `EORS <Rdn>,<Rm>` [Bitwise EXOR](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABHJDCJ)

## Schuif-bewerkingen

- `LSLS <Rd>,<Rm>,#<imm5>` [Logical Shift Left (5-bit immediate)](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABBDBAJ)

- `LSRS <Rd>,<Rm>,#<imm5>` [Logical Shift Right (5-bit immediate)](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABJHFCB)

## Kopiëren

- `MOVS <Rd>,<Rm>` [Move (register](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABJFFII)

- `MOVS <Rd>,#<imm8>` [Move (8-bit immediate](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABCDEDI)

## Vergelijken met nul en spring

- `CBZ <Rn>,<label>` [Compare and Branch on Zero](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABHABJG)

- `CBNZ <Rn>,<label>` [Compare and Branch on Non-Zero](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABHABJG)

## Vergelijken en springen als ...

- `CMP <Rn>,<Rm>` [Compare](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABJEHHE)

- `B<c> <label>` [Branch](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABEDEEJ)
  `<c>` =  [conditie](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#G11.4949511):
  
     - `EQ` Equal, Z == 1
     - `NE` Not Equal, Z == 0
     - `CS (HS)` Carry Set (unsigned Higher or Same), C == 1
     - `CC (LO)` Carry Clear (unsigned LOwer), C == 0
     - `MI` MInus, N == 1
     - `PL` PLus, N == 0
     - `VS` Overflow Set, V == 1
     - `VC` Overflow Clear, V == 0
     - `HI` unsigned HIgher, C == 1 and Z == 0
     - `LS` unsigned Lower or Same, C == 0 or Z == 1
     - `GE` signed Greater than or Equal, N == V
     - `LT` signed Less Than, N != V
     - `GT` signed Greater Than, Z == 0 and N == V
     - `LE` signed Less than or Equal, Z == 1 or N != V
     - `None (AL)` Always (unconditional) 

## Lezen en schrijven in het geheugen

- `LDR <Rt>,[<Rn>,<Rm>]` [Load Register (register) ](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABHDCDB)

- `LDR <Rt>,[<Rn>{,#<imm5>}]` [Load Register (5-bit immediate)](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABHCCAG)

- `LDR <Rt>,[SP,#<imm8>]` [Load Register (8-bit immediate)](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABHCCAG)

- `LDR <Rt>,<label>` [Load Register (literal)](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABIFAFG)

- `STR <Rt>,[<Rn>,<Rm>]` [Store Register (register)](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABFAAHB)

- `STR <Rt>,[<Rn>{,#<imm5>}]` [Store Register (5-bit immediate)](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABBECBC)

- `STR <Rt>,[SP,#<imm8>]` [Store Register (8-bit immediate)](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABBECBC)

## Spring naar subroutine en return

- `ADR <Rd>,<label>` [Address to Register](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABHCEEF)

- `BLX <Rm>` [Branch with Link and Exchange](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABCHBJH)

- `BX LR` [Branch and Exchange Link Register](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABEJAHC)



## Stack bewerkingen

- `PUSH {<register list>}` [Push Multiple Registers](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABBFBDF)

- `POP {<register list>}` [Pop Multiple Registers](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABEAAEJ)

- `SUB SP,SP,#<imm7>` [Subtract (SP minus 7-bit immediate)](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABDJDIA)

- `ADD SP,SP,#<imm7>` [ADD (SP plus 7-bit immediate)](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f#E11.BABFIGFA)


