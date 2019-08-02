Disassembling the code is easy, and computers are very good at it. What is difficult is to _label_ the original code, finding the meaning behind of function calls and memory manipulations.

Of course we can just read the disassembled sources in a text editor, understand what the assembly does, and label it accordingly. However this is a slow and difficult process–and, fortunately, there are tools to help us.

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
    ; Call address 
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


### Label data blocks

### Label memory locations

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

From there **the goal is to pick a function or a memory location, and understand what it does**, so that we can label it in the disassembled code. For this the process usually goes like this:

1. Pick a function instruction (for instance `call label_0A43`)
2. Understand what is does. For this you can either:
  - read the assembly,
  - set a breakpoint, to see when this function is called,
  - see what memory location it reads or changes,
  - observe the values changing in the memory viewer while the game runs,
  - use the debugger to replace the function by a `nop`, and see what change occur in the game
3. Open the assembly source (`src/code/bank*.asm`) or memory map (`src/constants/*`), and label the code or memory you identified the purpose of.
4. Rince and repeat.

### `awake` (for reading the code)

[Awake](https://github.com/kemenaran/awake) is a static GameBoy assembly explorer, specially tuned for exploring ZeldaGB and ZeldaDX. It allows to identify functions, loops, and to jump easily from functions to function. It makes much easier to follow the flow of the code and data during the game.

The tool was initially developed by @devdri. @kemenaran is currently writing some improvement to this tools, so that it can read debug symbols (otherwise no functions are labelled), and label functions from within the explorer.