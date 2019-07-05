# centerTheGUI 
Client Side

```local sx, sy = guiGetScreenSize() 
function centerTheGUI( guiElement ) 
    local width, height = guiGetSize( guiElement, false ) 
    local x, y = sx / 2 - width / 2, sy / 2 - height / 2 
    guiSetPosition( guiElement, x, y, false ) 
end 
```

window = guiCreateWindow( 349, 205, 332, 209, "GUI Window", false ) 
centerTheGUI( window ) 