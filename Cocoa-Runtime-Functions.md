# <u>Cocoa Runtime Functions</u>



### <u>Cocoa_Init</u>

```nim
    proc Cocoa_Init*() {.cdecl, importc: "Cocoa_Init".}
```

#### Initalizes the `Cocoa Runtime`. REQUIRED

---

### <u>Cocoa_Run</u>

```nim
    proc Cocoa_Run*(a2: ID) {.cdecl, importc: "Cocoa_Run".}
```

#### Passes control to the `Cocoa Runtime`. REQUIRED

---

### <u>Cocoa_Quit</u>

```nim
    proc Cocoa_Quit*(a2: ID) {.cdecl, importc: "Cocoa_Quit".}
```

#### Terminates the `Cocoa Runtime`

---

### <u>Cocoa_About</u>

```nim
    proc Cocoa_About*() {.cdecl, importc: "Cocoa_About".}
```

#### Displays `About` Dialog


