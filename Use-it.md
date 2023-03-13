PXEG is very easy to use. You just have to include the header file. Then you can use the functions to draw pixels on the screen.

A wiki is available in the wiki tab of the github repo

# How to compile ?

PXEG is a header only library. You just have to include the header file. Be careful, you have to link the SDL2 library to your project :

```bash
gcc -o my_program my_program.c -lSDL2
```

# Example

this is the simplest example of PXEG :

```c
#include "PXEG.h"

int main(int argc, char *argv[])
{
    PXEG_Window window;
    PXEG_Buffers *buffers = PXEG_init("Hello World", &window, 640, 480, 40, 40);

    PXEG_Update(&window, buffers);

    SDL_Delay(5000);

    PXEG_destroy(&window, buffers);

    return 0;
}
```

You can find more examples in the examples folder.