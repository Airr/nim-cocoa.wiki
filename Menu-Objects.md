# *<u>MENU Objects</u>*



### Example:

```nim
import Cocoa

const
    width = 800
    height = 600
    winStyle = NSWindowStyleMaskTitled or
               NSWindowStyleMaskClosable or
               NSWindowStyleMaskMiniaturizable or
               NSWindowStyleMaskResizable

var mainWindow: ID

proc main() =
    Cocoa_Init()

    mainWindow = newWindow("Nim Cocoa Module GUI Test", width, height, winStyle)

    # Can set menus up manually
    var f = newMenu("File")
    newMenuItem(f, "New","n",nil)
    newMenuItem(f, "Open...","o",nil)
    newMenuSeparator(f)
    newMenuItem(f, "Close","w",nil)
    newMenuItem(f, "Save","s",nil)
    newMenuItem(f, "Save As...","S",nil)
    newMenuSeparator(f)
    newMenuItem(f, "Page Setup...","P",nil)
    newMenuItem(f, "Print...","p",nil)

    # or use default menu setup
    newEditMenu()
    newFormatMenu()
    
    Cocoa_Run(mainWindow)

when isMainModule:
  main()

```

#### Note:  In order for menus to be accessible, you must bundle the app using the `bundle` command.



### <u>NSMenu</u>

```nim
    proc newMenu*(title: cstring): ID {.cdecl, importc: "createMenu".}
```

---

### <u>NSMenuItem</u>

```nim
    proc newMenuItem*(parent: ID, caption, key: cstring, `callback`:ACTION) {.cdecl, importc: "createMenuItem".}
```

---

### <u>NSMenuSeparator</u>

```nim
    proc newMenuSeparator*(parent: ID) {.cdecl, importc: "createMenuSeparator".}
```

---

### <u>Default File Menu</u>

```nim
    proc newFileMenu*() {.cdecl, importc: "createFileMenu".}
```

---

### <u>Default Edit Menu</u>

```nim
    proc newEditMenu*() {.cdecl, importc: "createEditMenu".}
```

---

### <u>Default Format Menu</u>

```nim
    proc newFormatMenu*() {.cdecl, importc: "createFormatMenu".}
```

---



