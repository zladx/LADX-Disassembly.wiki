Disassembling the code is easy, and computers are very good at it.

What is difficult is to **label** and comment the original code, finding the meaning behind of function calls and memory manipulations.

Of course we can just read the disassembled sources in a text editor, understand what the assembly does, and label it accordingly. However this is a slow and difficult process–but, fortunately, there are tools to help us.

**Table of contents**

- What to do
  - Label functions
  - Label data blocks
  - Label memory locations
  - Label constant values
- Tools
  - BGB
  - awake

## What to do

### Label functions

In the raw disassembly, functions are only referenced by their address. It looks like:

```asm
func_003_4563::
    ; This is the function originally located in bank 003, at address 4563
```

There are a few useful things to do with a raw function address like this:

- Cross-reference it (if it is called from bank 0)
- Label the function according to its purpose
- Document the inner workings of the function

#### Cross-reference a function

Functions called from bank 0 are usually called by memory address. Once a new bank is disassembled, by reading the code, we can actually infer that an address stands for a function in a specific bank.

For instance, considering the following code:

```asm
    ; Switch to bank $03
    ld   a, $03
    ld   [MBC3SelectBank], a
    ; Call function at address $4563
    call $4563
```

This obviously calls the address `$4563` in bank `$03`. So we can cross-reference the function, and rewrite it as:

```asm
    ld   a, BANK(func_003_4563)
    ld   [MBC3SelectBank], a
    call func_003_4563
```

This is good: now, even if the address of `func_003_4563` changes (or even is moved to another bank), the code will still be compiled correctly.

We can do even better: as calling a function in another bank (a "farcall") is done quite often, macros were written to shorten this sequence. So it can be rewritten as:

```asm
    callsb func_003_4563
```

`callsb` is a macro that will expand to exactly the code above (see `macros.asm` for more details).

#### Label a function according to its purpose

Gaining a generic understanding of what a function does as a whole (even without understanding the details) is quite useful: we can give it a name, and find it called in other places.

Some methods for understanding the general purpose of a function:

- Change the first instruction of the function to be a `ret` (return), to see what happens when the function is not executed;
- Use a tool to display the function as C-like code, and read it (like `awake`; see below);
- In last resort, read the assembly code.

### Label data blocks

A binary ROM has no fixed structure. At first glance, it just look like a bag of bytes–without clear separation between code, text, graphics, data… There are no metadata to tell the disassembler which parts are executable code, and which parts are data.

So we have to figure out the data parts ourselves.

By default, the disassembler considers everything as code. But sometimes we see a pattern like this:

```asm
    nop                  ; 5EA6: $00
    nop                  ; 5EA7: $00
    rst  $38             ; 5EA8: $FF
    add  a, b            ; 5EA9: $80
    add  a, b            ; 5EAA: $80
	
func_001_5EAB::          
    ld   hl, $5EA6       ; 5EAB:
    add  hl, de          ; 5EAE:
    ldh  a, [hl]         ; 5EB0:
```

Looking at this automatically-disassembled code, there are **several hints that some of this is actually data**:

```asm
    ; This sequence of code doesn't really make sense:
    ; usually code doesn't contains `nop` instructions,
    ; and adding the same value twice is dubious.
    nop                  ; 5EA6: $00
    nop                  ; 5EA7: $00
    rst  $38             ; 5EA8: $FF
    add  a, b            ; 5EA9: $80
    add  a, b            ; 5EAA: $80
	
func_001_5EAB::
    ; Loading a 2-bytes number into `hl` is a common pattern for accessing a memory address as data
    ld   hl, $5EA6       ; 5EAB:
    ; Also, adding a variable to `hl` is a common pattern for accessing an array-like data structure
    add  hl, de          ; 5EAE:
    ldh  a, [hl]         ; 5EB0:
```

All these hints point to one `$5EA6` being not code, but an array of data.

So we can rewrite it as:

```asm
data_001_5EA6::
    db $00, $00, $FF, $80, $80

func_001_5EAB::          
    ld   hl, data_001_5EA6 ; 5EAB:
    add  hl, de            ; 5EAE:
    ldh  a, [hl]           ; 5EB0:
```

In this version:

- We labelled the data address with a reference (`data_001_5EA6 `) rather than a raw numeric address;
- We converted the code into data instructions.

We still don't know exactly how this data is used, but at least we know it is data.

### Label memory locations

_#TODO_

### Label constant values

## Tools

### BGB (for dynamic analysis)

The [BGB emulator](http://bgb.bircd.org/) is a really nice GameBoy emulator, with a nice and complete debugger. It can set breakpoints on code and on memory access, and help you track the execution of the code.

BGB is originally written for Windows, but it works also well on macOS and Linux using Wine.

Here is how to use BGB for reverse-engineering the game:

1. Compile the game (`make all`).

    It produces `game.gbc` (a compiled rom identical to the original) and more importantly `game.map`, the debug symbols.

2. Open `game.gbc` in the [BGB emulator](http://bgb.bircd.org/).
3. Open the debugger, and jump to the `0000:0150` address. You'll see a function named `Start`. Notice how BGB knows the name of this function from the debug symbols.
4. You can now trace the execution of the code, set breakpoints, watchers, edit the memory, etc.

### `awake` (for reading the code)

[Awake](https://github.com/kemenaran/awake) is a static GameBoy assembly explorer, specially tuned for exploring ZeldaGB and ZeldaDX. It allows to identify functions, loops, and to jump easily from functions to function. It makes much easier to follow the flow of the code and data during the game.

The tool was initially developed by @devdri. @kemenaran is currently writing some improvement to this tools, so that it can read debug symbols (otherwise no functions are labelled), and label functions from within the explorer.