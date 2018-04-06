:octocat: [c-library](https://github.com/Mish7913/c-library/wiki) / [chr.h](https://github.com/Mish7913/c-library/wiki/chr.h) / **chr_to_wchr**
###### chr_to_wchr(const char * chr);
> _Convert multi byte char to wchar_t._

***
### :triangular_ruler: Parameters:
* **chr** - _char to convert._

***
### :cherry_blossom: Example:
```c
#include <iostream>
#include "chr.h"

int main (){
	char * text = "Χαίρετε";
	wchar_t * wchr = chr_to_wchr(text);
	wprintf(wchr);
}
```
***