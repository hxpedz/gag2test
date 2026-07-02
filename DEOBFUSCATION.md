# gag2.txt — Deobfuscation Report

Obfuscator: custom Lua bytecode VM (spoofed 'WeAreDevs v1.0.0' header).

Constant table `O`: 245 entries.
  - 99 decode to readable API/strings (below)
  - 146 decode to encrypted VM bytecode blobs (require devirtualization)

## Recovered plaintext constants (in table order)

  O[4] = 'QGyBpeCkDiQUM'
  O[6] = 'MhdKDqz7Tph1'
  O[7] = 'yWwsOlFjyAse'
  O[9] = 'Nkh3ANONkjbc'
  O[12] = 'CreateTab'
  O[15] = 'Oe6qihqJky4WNP'
  O[16] = 'ZaylXfe1lT3R'
  O[17] = 'Z7Jf02clirBWxG'
  O[18] = 'N8Y7LyLlMNSTvw'
  O[25] = '1IbpncvAURgp'
  O[30] = 'gmatch'
  O[32] = 'Set'
  O[36] = 'au1v0ebSFGvq'
  O[38] = ':'
  O[42] = 'CreateSlider'
  O[43] = 'floor'
  O[49] = ':k&'
  O[51] = 'task'
  O[52] = 'LUsnNjljy3wC'
  O[55] = 'CreateToggle'
  O[56] = 'UnequipTools'
  O[57] = 'iGyYuiSCJGvuaI'
  O[62] = 'CFrame'
  O[63] = 'ziAuUr4lKGgAtD'
  O[65] = 'CreateDropdown'
  O[68] = ':(%d*):'
  O[70] = 'l1'
  O[72] = '7678sJHiBxflQc'
  O[75] = '0XPB18ieBvgT0'
  O[78] = 'game'
  O[79] = '5Q5Smj2zfZCUV'
  O[82] = 'slWLKFfLzIGAOS'
  O[85] = 'gn5OrbbyngaBu'
  O[86] = 'len'
  O[88] = '9oAco5LMLJcHnQ'
  O[91] = 'FindFirstChild'
  O[95] = 'setmetatable'
  O[99] = 'mb7sJNfW0U4Lf'
  O[101] = 'typeof'
  O[106] = 'XoQp7JEfVxgI'
  O[108] = '__len'
  O[118] = 'jqnz4KqO6ADIva'
  O[119] = '3sqD'
  O[121] = 'table'
  O[123] = 'EquipTool'
  O[124] = 'qb10DG6bDu86p'
  O[128] = 'CreateButton'
  O[129] = 'LKn6onWeuHOeS'
  O[134] = 'GetChildren'
  O[135] = 'G5GdOBOOsnONe'
  O[136] = 'IsA'
  O[138] = 'pcall'
  O[139] = 'CreateWindow'
  O[141] = 'HttpGet'
  O[142] = 'Refresh'
  O[143] = '__metatable'
  O[150] = 'eTvOetbwiudfm7'
  O[151] = 'liqDLYqLhAUuOF'
  O[152] = 'Notify'
  O[154] = 'gsub'
  O[155] = 'unpack'
  O[158] = 'diU8DRN6AKq0'
  O[161] = 'l2'
  O[164] = 'CbGqJ'
  O[165] = 'Wait'
  O[170] = '0bs9agGElrw89H'
  O[171] = 'AWesl19fssiFD'
  O[179] = 'eAylwNTa05tUP'
  O[180] = 'tonumber'
  O[181] = 'GetPlayers'
  O[184] = 'error'
  O[185] = 'loadstring'
  O[187] = 'FindFirstChildOfClass'
  O[189] = 'CreateParagraph'
  O[191] = 'IRLyGuGEpoFN'
  O[194] = 'byte'
  O[197] = 'Tamper Detected!'
  O[198] = '__index'
  O[203] = 'Od6aSse6mVK6'
  O[204] = 'string'
  O[206] = 'Vector3'
  O[207] = 'dTqJz7jw8jhat'
  O[208] = 'workspace'
  O[211] = 'math'
  O[212] = 'kI5eigyzCY82z'
  O[214] = 'yn3fYtW6q3bNDz'
  O[215] = 'concat'
  O[223] = 'wBlcK0ch573Ezr'
  O[224] = '1sxK5WiiJXx'
  O[225] = 'PhWZdosm5UGW'
  O[227] = '__gc'
  O[229] = 'remove'
  O[231] = 'char'
  O[232] = 'GetService'
  O[236] = 'NiXPCAXulG'
  O[239] = 'nsRmpEyz0Oeyf'
  O[242] = 'random'
  O[243] = 'CreateLabel'
  O[244] = 'tostring'
## What the script does (from recovered constants)

This is a **Roblox exploit/GUI script** (target appears to be a "Grow a Garden"-style game — `gag2`). Grouped by purpose:

**UI library — Rayfield-style menu**
`CreateWindow`, `CreateTab`, `CreateToggle`, `CreateSlider`, `CreateButton`,
`CreateDropdown`, `CreateLabel`, `CreateParagraph`, `Notify`, `Refresh`, `Set`
→ builds an on-screen cheat menu.

**Remote code loading**
`game`, `HttpGet`, `loadstring` → fetches and executes external Lua at runtime
(the UI library and/or payload). The URL is stored inside the encrypted VM
bytecode, so it is not visible as a plaintext constant.

**Game manipulation**
`workspace`, `GetService`, `FindFirstChild`, `FindFirstChildOfClass`,
`GetChildren`, `GetPlayers`, `IsA`, `EquipTool`, `UnequipTools`,
`CFrame`, `Vector3` → tool auto-equip and teleport/positioning logic.

**Scheduling / control flow**
`task`, `Wait`, `pcall`, `error`, `l1`/`l2` (loop labels).

**Anti-tamper (obfuscator self-protection)**
`Tamper Detected!` plus metamethod traps `__index`, `__len`, `__metatable`,
`__gc`, `setmetatable` → the VM detects hooking/debugging and bails out.

**Std-lib helpers pulled into the VM**
`string`/`gsub`/`gmatch`/`byte`/`char`/`len`/`concat`, `math`/`floor`/`random`,
`table`/`remove`/`unpack`, `tonumber`/`tostring`/`typeof`.
Patterns `:(%d*):` and `:` suggest colon-delimited data parsing.

## What is NOT recoverable by static decode

The 146 binary blobs are the VM's **encrypted bytecode** (the actual
instructions and any secret strings like the HttpGet URL). Recovering readable
source from them = **devirtualization**: writing an emulator for this specific
VM, tracing the opcode dispatch (the giant `if b<... then` tree at the tail),
and lifting the instruction stream back to Lua. That is a much larger effort and
yields decompiled pseudo-source, not the author's original names.

The ~12–14-char random-looking strings (e.g. `QGyBpeCkDiQUM`) are likely a
second encryption layer decrypted at runtime with a key held in the bytecode —
also not statically recoverable.
