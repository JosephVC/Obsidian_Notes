
https://phrack.org/issues/49/smashing-the-stack-for-fun-and-profit

**Computer buffer**
- contiguous block of memory that contains multiple instances of the same data type
- also called buffer arrays or character arrays
- in C, arrays can be static or dynamic 
	- **static variables** - allocated at load time on the stack
	- **dynamic variables** -  allocated at run time on the stack
	- **overflow** - go beyond the bounds of a given variable