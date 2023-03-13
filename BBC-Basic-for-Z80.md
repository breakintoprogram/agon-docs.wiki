# What is BBC Basic for Z80?

The original version of BBC Basic was written by Sophie Wilson at Acorn in 1981 for the BBC Micro range of computers, and was designed to support the UK Computer Literacy Project. R.T.Russell was involved in the specification of BBC Basic, and wrote his own Z80 version that was subsequently ported to a number of Z80 based machines. [I highly recommend reading his account of this on his website for more details](http://www.bbcbasic.co.uk/bbcbasic/history.html).

As an aside, R.T.Russell still supports BBC Basic, and has ported it for a number of modern platforms, including Android, Windows, and SDL, which are [available from his website here](https://www.bbcbasic.co.uk/index.html).

# Implementation on the Agon Light

If you are not familiar with the BASIC programming language, or need a refresher on BBC BASIC, please refer to the [official documentation here](https://www.bbcbasic.co.uk/bbcbasic/mancpm/index.html), specifically chapters 1 to 4, and the appendices from A onwards.

# Changes specific to Agon Light

## Star Commands

The following * commands are supported

### *BYE

Exit BASIC and return to MOS.

### *EDIT linenum

Pull a line into the editor for editing.

### *FX osbyte, params

Execute an OSBYTE command.

### *VERSION

Display the current version of BBC BASIC

In addition, any of the MOS commands can be called by prefixing them with a *

See the MOS documentation for more details

## BASIC

The following statements differ from the BBC Basic standard:

### LOAD
### SAVE

The following file extensions are supported:

- `.BBC`: LOAD and SAVE in BBC BASIC for Z80 tokenised format
- `.BAS`: LOAD and SAVE in plain text format 

If a file extension is omitted, ".BBC" is assumed. File extensions `.TXT` and `.ASC` are equivalent to `.BAS`

### MODE n

The modes differ from those on the BBC series of microcomputers. Please refer to the VDP documentation for more details.

### COLOUR c
### COLOUR l,p
### COLOUR l,r,g,b

If one parameter is passed:

- If c is between 0 and 79, the foreground text colour will be set
- If c is between 128 and 207, the background text colour will be set

For paletted modes, it is possible to change the logical (palette) colour for a physical one:

- `COLOUR l,p`: Set the logical colour l to the physical colour p
- `COLOUR l,r,g,b`: Set the logical colour l to the physical colour rgb value

Note that the AGON has four levels per colour component: &00, &55, &AA and &FF.

### GCOL mode,c

Set the graphics colour to c; mode is currently ignored.

### POINT(x,y)

This returns the index of the colour at pixel position (x, y)

### PLOT mode,x,y

Plot supports the following operations:

- 4: Move
- 5: Line
- 80: Filled Triangle
- 144: Circle with radius specified either by x or y
- 148: Circle passing through point x,y

### GET$(x,y)

Returns the ASCII character at position x,y

### SOUND channel,volume,pitch,duration 

- `Channel`: 0 to 2
- `Volume`: 0 (off) to -15 (full volume)
- `Pitch`: 0 to 255
- `Duration`: -1 to 254 (duration in 20ths of a second, -1 = play forever)

### VDU

The VDU commands on the Agon Light will be familiar to those who have coded on Acorn machines. Please read the VDP documentation for details on what VDU commands are supported.