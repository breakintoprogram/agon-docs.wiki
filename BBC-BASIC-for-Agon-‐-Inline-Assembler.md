# How to use the inline assembler

BBC BASIC was rather unique in the way that the language provided support for inline 6502 assembler. BBC BASIC for Z80 carries on this trend with a built in Z80 assembler which is used in pretty much the same way.

For more details on using the assembler, please read [this section](https://oldpatientsea.github.io/agon-bbc-basic-manual/0.1/bbc3.html) in the BBC BASIC (Z80) manual.

### Example

```
   10 REM Assembler Stub
   20 :
   30 :
   40 DIM code 1024: REM This reserves 1024 bytes for the assembled code
   50 :
   60 REM Z80 code
   70 :
   80 FOR I%=0 TO 3 STEP 3
   90   P%=code
  100   [
  110     OPT I%
  130     LD BC, 1234
  140     RET
  960   ]
  970 NEXT
  980 :
  990 STOP
```
The assembly language code is assembled in two passes, controlled by the FOR/NEXT loop.

The resultant code can be executed by using either the CALL or USR functions from BASIC.

## Changes for the Agon versions of BBC BASIC

### BBC BASIC for Z80

This is pretty much the same as stock BBC BASIC for Z80 with the addition of the MLT instruction

### BBC BASIC for eZ80

The assembler has had a thorough overall with the addition of the following features:

- The program counters P% and O% are now 24-bit
- All the additional eZ80 instructions are supported
- The pseudo-instruction ADL allows the user to switch the assembler compilation between ADL and Z80 mode
- DEFL has been added for defining 24-bit values
- The eZ80 instruction postfixes are supported (.LIS, .SIL, .SIS, .LIL, .S, .L, .IS, .IL)