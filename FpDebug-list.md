## Todo list
* Add property startExecutable to start gdbserver when debug session starts
* Simple script-like commands to specify initialization sequence. Examples:
  * atbackend.exe - monitor device atmega328p | load (code to target) | break PASCALMAIN (or anywhere else?) | monitor reset
  * Other examples?
* Change TBreakLocationEntry to store variable length OrigValue. AVR uses 2 byte break, Xtensa 2 or 3 bytes, ARM 2 or 4 (?) bytes, x86 uses 1 byte, m68k 2 bytes...
  * This will create a broken instruction view if a gdbserver uses software break points and fpdebugger tries to replace the break instruction with the original op code in the displayed information.
* Call stack code needed for AVR
* Fix memory leak on disassembly of first instruction
* Fix memory leak when iterating through sections in TRspConnection.Init for uploading code.
* Move code upload to target specific class, at the moment it contains some AVR specific logic.  Or generalize the logic...