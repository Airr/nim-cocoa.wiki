# Window Object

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

   Cocoa_Run(mainWindow)

when isMainModule:
  main()
```

### <u>NSWindow</u>:

```nim
proc newWindow*(title: cstring, width, height: int, style: int): ID 
```

#### Creates new window

---
