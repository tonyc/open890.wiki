## About Macros

Macros are programmable buttons that you can use to customize the open890 interface to your own needs.

Macros are configured using the file `config/config.toml`. By default, this file does not exist, but you can copy `config/example.config.toml` to this file, which will be automatically read when you load the main interface.

## File format

The file format is TOML, but it should be fairly self-explanatory. Macro buttons are added to the UI in the order they are defined.

A macro definition has three components - A *header*, a *label* and a *list of commands*.

The header must always be the string `[[ui.macros]]` on its own line.
`label` is plain text that will appear as the text in the button.
`commands` is a list of one or more commands to send to the radio when the button is clicked.

Additionally, comments in the config file are written `# like this`

The full command set for the TS-890 is available at https://www.kenwood.com/i/products/info/amateur/pdf/ts890_pc_command_en_rev1.pdf

One special command is implemented:
```
DEnnn
DElay the next command by (nnn * 10) milliseconds, where nnn is 0 ... 255
```
The `DE` command is useful for inserting pauses between commands to handle any sort of timing issues that may arise.

## Sample macro definition

```toml
[[ui.macros]]
label = "40m SKCC CW"
commands = [
  "FR0",
  "FA00007055000",
  "DE100",
  "OM07",
  "BS32",
  "DE100",
  "BS43",
  "DE100",
  "FL00",
  "SL009",
  "SH0080"
]

[[ui.macros]]
label = "20m FT8"
commands = [
  "FR0",            # VFO A
  "FA00014074000",  # VFO A freq
  "DE100",          # DELAY 1000ms
  "BS32",           # auto-scroll mode
  "BS40",           # bandscope span 5 khz
  "BSE",            # bandscope shift
  "BSK2",           # bandscope shift -2
  "OM02",           # USB
  "SL000",          # low cut 0 hz
  "SH0024",         # hi cut 3000 hz
  "FL00",           # FIL A
  "NR0",            # NR off
]
```