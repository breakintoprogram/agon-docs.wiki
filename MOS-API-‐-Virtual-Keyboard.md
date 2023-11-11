This feature was introduced from MOS 1.04 RC2 and VDP 1.04 RC2

The Virtual Keyboard was set up primarily for BBC BASIC to emulate INKEY(-n), where n is one of the numbers in the virtual keycode list in this article. It allows for the user to detect multiple key presses from within a BASIC program. Where possible, the numbers match those in the Acorn standard for compatibility with typed-in programs.

Example: Check for cursor keys being pressed in BASIC
```
   10 CLS
   20 PRINT TAB(0,0);
   30 PRINT "UP ";INKEY(-58);" "
   40 PRINT "DOWN ";INKEY(-42);" "
   50 PRINT "LEFT ";INKEY(-26);" "
   60 PRINT "RIGHT ";INKEY(-122);" "
   70 GOTO 20
```
## Via MOS

It is possible to read this keymap directly; it is stored in a bit-packed 16-byte table, where each bit position corresponds to a value in the table, where bit 0 is keycode 1 and bit 127 is keycode 128.

Example: Reading a virtual keycode in ADL mode (24-bit):
```
	MOSCALL	mos_getkbmap
	BIT	1, (IX + 3)		; Test bit 25 of the virtual keymap (keycode 26 = LEFT)
```
Example: Reading a virtual keycode in Z80 mode (16-bit):
```
	MOSCALL	mos_getkbmap
	BIT.LIL	1, (IX + 15)		; Test bit 121 of the virtual keymap (keycode 122 = RIGHT)
```

## Virtual Keycodes

| Code | Key           | Code | Key          | Code | Key        | Code | Key          |
|:-----|:--------------|:-----|:-------------|:-----|:-----------|:-----|:-------------|
| -001 | Shift         | -017 | Q            | -033 | F0/Print   | -049 | 1            |
| -002 | Ctrl          | -018 | 3            | -034 | W          | -050 | 2            |
| -003 | Alt           | -019 | 4            | -035 | E          | -051 | D            |
| -004 | Left Shift    | -020 | 5            | -036 | T          | -052 | R            |
| -005 | Left Ctrl     | -021 | F4           | -037 | 7          | -053 | 6            |
| -006 | Left Alt      | -022 | 8            | -038 | I          | -054 | U            |
| -007 | Right Shift   | -023 | F7           | -039 | 9          | -055 | O            |
| -008 | Right Ctrl    | -024 | -            | -040 | 0          | -056 | P            |
| -009 | Right Alt     | -025 | ^            | -041 | _          | -057 | [            |
| -010 | Mouse Select  | -026 | Left         | -042 | Down       | -058 | Up           |
| -011 | Mouse Menu    | -027 | Keypad 6     | -043 | Keypad 8   | -059 | Keypad +     |
| -012 | Mouse Adjust  | -028 | Keypad 7     | -044 | Keypad 9   | -060 | Keypad -     |
| -013 |               | -029 | F11          | -045 | Break      | -061 | Keypad Enter | 
| -014 |               | -030 | F12          | -046 | ` ~        | -062 | Insert       |
| -015 |               | -031 | F10          | -047 |            | -063 | Home         |
| -016 |               | -032 | Scroll Lock  | -048 | Backspace  | -064 | PgUp         |
|      |               |      |              |      |            |      |              |
| -065 | Caps Lock     | -081 | Shift Lock   | -097 | TAB        | -113 | Escape       |
| -066 | A             | -082 | S            | -098 | Z          | -114 | F1           |
| -067 | X             | -083 | C            | -099 | Space      | -115 | F2           |
| -068 | F             | -084 | G            | -100 | V          | -116 | F3           |
| -069 | Y             | -085 | H            | -101 | B          | -117 | F5           |
| -070 | J             | -086 | N            | -102 | M          | -118 | F6           |
| -071 | K             | -087 | L            | -103 | , <        | -119 | F8           |
| -072 | @             | -088 | ;            | -104 | . >        | -120 | F9           |
| -073 | :             | -089 | ]            | -105 | / ?        | -121 |              |
| -074 | Return        | -090 | Delete       | -106 | Copy/End   | -122 | Right        |
| -075 | Keypad /      | -091 |              | -107 | Keypad 0   | -123 | Keypad 4     |
| -076 | Keypad Del    | -092 | Keypad *     | -108 | Keypad 1   | -124 | Keypad 5     |
| -077 | Keypad .      | -093 | Keypad ,     | -109 | Keypad 3   | -125 | Keypad 2     |
| -078 | Num Lock      | -094 | Keypad = +   | -110 |            | -126 | WinLeft      |
| -079 | PgDn          | -095 |              | -111 |            | -127 | WinRight     |
| -080 |               | -096 | _            | -112 |            | -128 | WinMenu      |
