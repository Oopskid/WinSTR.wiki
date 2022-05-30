# VKeys input manager

**Reference:** `#include "VKeys.h"`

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