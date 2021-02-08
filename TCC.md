# Create dll

## Create dll.c and paste this code
```cpp
#include <windows.h>
#define DLL_EXPORT __declspec(dllexport)

DLL_EXPORT void HelloWorld (void)
{
    MessageBox (0, "Hello World!", "From DLL", MB_ICONINFORMATION);
}
```
## Run this command to create dll.dll
```
tcc -shared dll.c
```

# Using dll

## Create hello_dll.c and paste this code
```cpp
#include <windows.h>

void HelloWorld (void);
int WINAPI WinMain(HINSTANCE hInstance,HINSTANCE hPrevInstance,LPSTR lpCmdLine,int nCmdShow)
{
	HelloWorld();
	return 0;
}
```
## Run this command
```
tcc hello_dll.c dll.def
```

# Create Console/Windows Hello World

## Create hello_world.c and paste this code
```cpp
#include <windows.h>

int main()
{
	MessageBoxA(0, "Hello World!", "Console App", 0);
	return 0;
}
```
## Run this command  (MessageBoxA is in user32.dll)
```
tcc.exe hello_world.c -luser32
```

## For Windows Hello World replace main with this
```cpp
int WINAPI wWinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPWSTR lpCmdLine, int nCmdShow)
```
# cmd Params
### Define Macro with -D
```
-DCONSOLE
```
### Predefined macros:
```
tcc -E -dM - < nul

#define __TINYC__ 927
#define __STDC__ 1
#define __STDC_VERSION__ 199901L
#define __STDC_HOSTED__ 1
#define __i386__ 1
#define __i386 1
#define i386 1
#define _WIN32 1
#define __SIZE_TYPE__ unsigned int
#define __PTRDIFF_TYPE__ int
#define __ILP32__ 1
#define __WCHAR_TYPE__ unsigned short
#define __WINT_TYPE__ unsigned short
#define __BASE_FILE__ "<stdin>"
```

# Source

<https://github.com/Amorph/tcc/tree/master/win32/examples>  
<https://github.com/Amorph/tcc/blob/master/win32/tcc-win32.txt>