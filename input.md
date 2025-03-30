Handling Input in Echlib 🎮
To make your game interactive, you need to handle keyboard and mouse input. Echlib provides functions to detect key presses, mouse clicks, and more.

1. Checking for Key Presses
To check if a key is pressed, use:

``IsKeyPressed()```
 
```
if (ech::IsKeyHeld(ech::KEY_W)) {
    // Move up
}
```

Note
ech::IsKeyHeld returns true only while the key is held down.

If you only want to check when the key is first pressed, use:


```
if (ech::IsKeyHeld(ech::KEY_SPACE)) {
    // Jump
}
```
```
IsKeyHeld→ Runs as long as the key is held.

IsKeyPressed → Only runs once when the key is first pressed.
```
3. Checking for Mouse Input
To check if a mouse button is pressed:

```
if (ech::IsMouseButtonPressed(ech::MOUSE_LEFT_BUTTON)) {
    // Left mouse button clicked
}
```
# Note
Mouse buttons are:
```
ech::MOUSE_LEFT_BUTTON

ech::MOUSE_RIGHT_BUTTON

ech::MOUSE_MIDDLE_BUTTON
```

4. Getting Mouse Position
To get the mouse cursor's position:

```ech::Vector2 mousePos = ech::GetMousePosition();```
You can then access:


5. Full Example: Basic Movement
This example moves a rectangle using keyboard input.

```
#include "echlib.h"  

#include "echlib.h"  
#include <iostream>  // Include for std::cout

int main() {
    ech::MakeWindow(800, 600, "Input Example");
    ech::SetTargetFps(60);

    double rectX = 400, rectY = 300;
    double speed = 0.05;

    while (!ech::WindowShouldClose()) {
        // Move with arrow keys
        if (ech::IsKeyHeld(KEY_UP)) rectY += speed;
        if (ech::IsKeyHeld(KEY_DOWN)) rectY -= speed;
        if (ech::IsKeyHeld(KEY_LEFT)) rectX -= speed;
        if (ech::IsKeyHeld(KEY_RIGHT)) rectX += speed;


        ech::StartDrawing();
        ech::ClearBackground(ech::BLACK);

        // Draw the rectangle
        ech::DrawRectangle(rectX, rectY, 50, 50, ech::DARK_GREEN);

        ech::EndDrawing();
    }

    ech::CloseWindow();
    return 0;
}

```
This example: ✅ Moves a rectangle with arrow keys.
✅ Shows real-time mouse position on the screen.

Now you know how to handle input in Echlib! 🚀