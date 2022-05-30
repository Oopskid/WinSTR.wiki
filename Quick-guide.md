# Framework fundamentals

## Preprocessor

### Overview
Reference the core framework via `#include <WSTR.h>`

The framework is flexible and can be customized. Functionality and scope can be adapted through preprocessor defines. All options should be set _before_ including the core framework header. While separate components of the framework can be enabled from independent sources, only the top-most options will be considered for each component i.e. options can be set for the entire source at the highest level.

```
//Example framework import

//Options
#define WIN32_LEAN_AND_MEAN
#define WIN_SOCK
...

//Always last
#include <WSTR.h> 

//WinSTR core namespace
using namespace WSTR;
```
### Options

* Import of the base windows API is automatic
  * Additional common features and protections are also automatically enabled. These can be disabled by defining `WIN_CLASSIC` to regain factory default (**not recommended**)
  * Define `WIN32_LEAN_AND_MEAN` to exclude large/uncommon features
* Define `WIN_SOCK` to use the winsock2 library
  * Note that winsock is _officially_ deprecated
* Define `WIN_GDI` to use the GDI graphics library
  * Instead define `GDI_PLUS` for the expanded GDI+ version
    * GDI+ still has to be activated before first use with `GdiplusStartup(...)`