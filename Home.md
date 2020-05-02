# Welcome to wiki for optimization of the Hesh_table with asm!
*  The -O0 directive was included for this research
*  Research were conducted on device: Intel Core 2 Quad Q6600, win7 x64 ultimate
*  Small part of **war and peace** using for heshing text
## Problem finding
To start, I searched for the slowest part of program. I used the **gprof** for profile code. And got such results:

_//For the future I advise you to use others profiler.//_


![](https://user-images.githubusercontent.com/27261970/78818173-ef227400-79dc-11ea-8810-80236fd862ed.png)

## Correction
This means the longest function is search.
I replace:
```сpp
if (((element<T>*)temp_point)->data_ == value){
	return (element<T>*) temp_point;
}
temp_point = ((element<T>*)temp_point)->next_;
```
to assembly insert
```asm
asm(    ".intel_syntax noprefix\n\t"
	"cmp dword ptr [%0], %1\n\t"
	"jne .l1\n\t"
	"ret\n\t"

".l1: \n\t"
	"mov ax, WORD PTR [rax+8]\n\t"

	".att_syntax prefix\n\t"

	:"+r" (temp_point)
	:"r" (value)
	:"%rax"
);
```
Result:

![](https://user-images.githubusercontent.com/27261970/78818480-6a842580-79dd-11ea-9029-fa77b8fe3cbb.png)

Already 87.5% from all time of the program. 

***

Then I replace search function on asm function.
Declared asm function in c++ code:
```cpp
extern "C" void* searchByValueAsm (void*, unsigned int, long long);
```
asm_func.asm
```asm
section .text
	global searchByValueAsm
searchByValueAsm:
		mov rax, rcx
		mov rcx, r8
		
	.loop:	cmp dword [rax], edx
		jne .not_find
		ret
		
	.not_find:
		mov rax, qword [rax+8]
		loop .loop
	
		xor rax, rax
		ret
```
And result:

![](https://user-images.githubusercontent.com/27261970/78818956-23e2fb00-79de-11ea-8add-4b9c3aab8f75.png)

## Conclusion
Good optimization of the program done. Percentage time on this part of the program reduced from 96.15% to 81.82%.
Then I testing this optimization using _<windows.h>_ and got numbers: 
* 4.38sec with C function
* 2.6sec with insert asm
* 2.3sec with full asm function