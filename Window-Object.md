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
#### WINDOW STYLES
`NSWindowStyleMaskBorderless`
##### Borderless Window
`NSWindowStyleMaskTitled`
##### Enabled Title Bar
`NSWindowStyleMaskClosable```
##### Enables Close Button
`NSWindowStyleMaskMiniaturizable`
##### Enables Minimize Button
`NSWindowStyleMaskResizable`
##### Allows Window Resizing
`NSWindowStyleMaskUtilityWindow`
##### Utility Window
`NSWindowStyleMaskDocModalWindow`

`NSWindowStyleMaskNonactivatingPanel`

`NSWindowStyleMaskUnifiedTitleAndToolbar`

`NSWindowStyleMaskHUDWindow`

`NSWindowStyleMaskFullScreen`

`NSWindowStyleMaskFullSizeContentView`



