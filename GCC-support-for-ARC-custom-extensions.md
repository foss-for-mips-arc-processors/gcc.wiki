# GCC's support for ARC custom extensions

##Using a global asm helper file containing the definition of the custom instructions:

* Define the new assembly instruction in the global assembly helper file (e.g., mycustom.s):  

   .extInstruction chk_pkt, 0x07, 0x01, SUFFIX_NONE, SYNTAX_2OP
		 
* Define the inline assembly wrapper in a C-source file : 

   ```C
   #define chk_pkt(src)  ({ long __dst_;                                   \
      __asm__ ( "chk_pkt  %0, %1\n\t"                                      \
                    :"=r" (__dst_)                                         \
                    : "r" (src));                                          \
      __dst_;})
    ```

* Use the custom instruction:

	result =chk_pkt(deltachk);
 
* Compile,assemble and link it like this (order is important):

	arc-elf32-gcc –O1 –Wa,mycustom.s foo.c
 
##Using only defines at the C source level:

* In a header file, define a macro to build a two operand custom instruction:

   ```C
   #define intrinsic_2OP(NAME, MOP, SOP)                        \
	  ".extInstruction " NAME "," #MOP ","                  \
          #SOP ",SUFFIX_NONE, SYNTAX_2OP\n\t"
   ```

* Now instantiate the extension instruction only once:

   ```C
   __asm__ (intrinsic_2OP ("chk_pkt", 0x07, 0x01));
   ```

* Define a macro for the custom instruction to be used in C sources:

   ```C
   #define chk_pkt(src) ({long __dst;                                \
	      __asm__ ("chk_pkt %0, %1\n\t"                          \
		         : "=r" (__dst)                              \
		         : "r" (src));                               \
              __dst;})
   ```

* Use the custom instruction in C-sources:

	result = chk_pkt(deltachk);
		 
* Compile,assemble and link it like this:

	arc-elf32-gcc –O1 foo.c
 

For reference the header file for the above example looks like this:

```C
#ifndef _EXT_INSTRUCTIONS_H_
#define _EXT_INSTRUCTIONS_H_

#define intrinsic_2OP(NAME, MOP, SOP)                                           \
    ".extInstruction " NAME "," #MOP "," #SOP ",SUFFIX_NONE, SYNTAX_2OP\n\t" 

__asm__ (intrinsic_2OP ("chk_pkt", 0x07, 0x01));

#define chk_pkt(src) ({long __dst;                         \
        __asm__ ("chk_pkt %0, %1\n\t"                      \
	        : "=r" (__dst)                             \
	        : "r" (src));                              \
         __dst;})

#endif /* _EXT_INSTRUCTIONS_H_ */
```

N.B. We can generate a no operation instruction using the SYNTAX_2OP. The idea is to use the **OP 0,u6** variant of the opcode for this task:

```C
__asm__ (intrinsic_2OP ("chk_pkt_nop", 0x07, 0x01));

#define chk_pkt_nop ( __asm__ __volatile__ ("chk_pkt_nop 0,0\n\t"))
```

Using the inline assembly can prove difficult if one is using complex instructions.  It is recommended to check always if the output/input constrains are matching the instruction definition. In the above example, my assumption is that the custom instruction can access all the “r” registers. If this is not the case, then we should take special care when making the #define(using mov/lr/sr/aex instructions for example).  We can also define extension core registers using “.extCoreRegister” assembly directive. Probably here, we can do an application note if it is not there yet.
 


References:

* GNU assembler manual from our release:  Arc Machine Directives [Link](https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/releases)

* GCC –Inline assembly –Howto [Link](http://www.ibiblio.org/gferg/ldp/GCC-Inline-Assembly-HOWTO.html)