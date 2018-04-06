:octocat: [c-library](https://github.com/Mish7913/c-library/wiki) / [chr.h](https://github.com/Mish7913/c-library/wiki/chr.h) / **wchr_to_chr**
###### wchr_to_chr(const wchar_t * wchr);
> _Convert multi byte wchar_t to char._

***
### :triangular_ruler: Parameters:
* **wchr** - _wchar_t to convert._

***
### :cherry_blossom: Example:
```c
#include <iostream>
#include "chr.h"

int main (){
	wchar_t * text = L"Χαίρετε";
	char * chr = wchr_to_chr(text);
	printf(chr);
}
```
***