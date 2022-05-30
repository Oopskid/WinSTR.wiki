# Virtual keys input manager

**Reference:** `#include "VKeys.h"`

**Namespace:** WSTR::VKeys

## Overview

A handler of virtual key events as communicated by the windows message queue.

Typical pipeline:
* Register caught keystroke events
* Query virtual keys in the application
* Clear disposable events at the end of the application loop

## Registration

`VKeys::keyDown(char key);`

Register a virtual key has been pressed. Continuous calls do nothing. `O(1)` complexity.

`VKeys::keyUp(char key);`

Register a virtual key has been released. Continuous calls do nothing. `O(1)` complexity.

## Query

`bool VKeys::isKeyDown(char key);` 

Returns if a virtual key is currently being held down. Expendable - can be queried many times. `O(1)` complexity.

`bool VKeys::isKeyPress(char key);`

Returns if a virtual key is released this cycle. Expendable - can be queried many times. `O(1)` complexity.

`bool VKeys::isKeyJustDown(char key);`

Returns if a virtual key was just pressed this cycle. Expendable - can be queried many times. `O(1)` complexity.

## Cleanup

`VKeys::clearPresses();`

Signals the end of an application cycle. Cleans up all disposable events. `O(n)` complexity in key events at worst.

# Mouse pointer input manager

**Reference:** `#include "MousePointer.h"`

**Namespace:** WSTR::MousePointer

## Overview

A generic interface to a pointer device e.g. mouse driver.

Typical pipeline:
* Register caught movement and button events
* Query events in the application
* Clear disposable events at the end of the application loop

## Registration

`MousePointer::onMouseMove(short localX, short localY);`

Register a new local location of the pointer. Continuous calls are properly collected. `O(1)` complexity.

## Query

`bool MousePointer::isMoved();` 

Returns if the pointer was moved from last cycle. Expendable - can be queried many times. `O(1)` complexity.

`short MousePointer::getX();` `short MousePointer::getY();` 

Returns the local pointer coordinate. Expendable - can be queried many times. `O(1)` complexity.

`short MousePointer::getDX();` `short MousePointer::getDY();` 

Returns the local pointer coordinate difference during this cycle. Expendable - can be queried many times. `O(1)` complexity.

## Cleanup

`MousePointer::clearEvents();`

Signals the end of an application cycle. Cleans up all disposable events. `O(1)` complexity.

## Manipulation

`MousePointer::setGlobalOffset(short offsetX, short offsetY);`

Sets the offset from pointer local space to global space. Does not leave an event trace. `O(1)` complexity.

`MousePointer::setMousePosition(short localX, short localY);`

Teleports the pointer to a position in its local space. Does not leave an event trace. Makes a system call. `O(1)` complexity.