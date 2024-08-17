The file is big endian

## Procedure Table

The file starts with an header defining the Procedure Table and terminate with 4 bytes of 0 (0x00 0x00 0x00 0x00)

A Procedure Table entry is composed by 2 u16 values

ProcedureTableEntry {
    u16 id;
    u16 offset;
}


The first procedure has id = 0x00 and is the "Main" procedure.

Every OpCode is 1 byte long and can have parameters

# Commands

### SCRIPT

OpCode: 0x40

Params
- u16 lenght: lenght of the procedure in bytes (including 2 bytes for the parameter)

### COMMAND

OpCode: 0x60
Params
- u16 lenght: lenght of the command in bytes (including 2 bytes for the parameter)
- u8 command_id:

Command Ids

```
    # Keywords commands
    IF =        0x0d86
    EVAL =      0x64c0
    RETURN =    0xcd3a
    FOREACH =   0x7636
    # Regular commands
    MESG =      0x22ff
    TRAP =      0xd4cb
    CHARA =     0x9906
    MAP =       0xc091
    MAPDEF =    0x7d50
    CAMERA =    0xeee9
    LIGHT =     0x306a
    START =     0x9a1f
    LOAD =      0xc8bb
    RADIO =     0x24e1
    RESTART =   0xe43c
    DEMO =      0xa242
    NTRAP =     0xdbab
    DELAY =     0x430d
    PAD =       0xcc85
    VARSAVE =   0x5c9e
    SYSTEM =    0x4ad9
    SOUND =     0x698d
    MENU =      0x226d // Change some Game State flags depending on the parameter
    RAND =      0x925e
    FUNC =      0xe257 # not sure!
    DEMODEBUG = 0xa2bf
    PRINT =     0xb96e
    JIMAKU =    0xec9d # "subtitle"
```


#### MENU


### OPTION

OpCode: 0x50

Params
char option_id: 
- j (0|1)
- n (0|1)
- s (0|1)
- l (0|1,3|2)
- r (0|1|2|3)
- p (0|1)
- s (u8) // set radar scale
- w vararg 32bitfield? //weapon 
- i vararg 32bitfield? //item

