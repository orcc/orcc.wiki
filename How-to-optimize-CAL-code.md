In front of the compiler limits to optimize the high-level description of an application, we present here
an example of a handmade optimized kernel code. 

1. Identify the code to optimize and move it in its own procedure or function.
2. Add the optimized version to the library (located in `$ORCC/eclipse/plugins/net.sf.orcc.backends/src/runtime/`. Knowing that the new functions have to use the same parameters than their equivalents in CAL.
3. Add the directive `@optimize_c` on top of the CAL procedure to identify the optimized version of the procedure. The directive is based on the following syntaxe `@optimize_c(condition="CONDITION", name="NAME") where NAME is the name of the optimized kernel and CONDITION is a predefined condition that enable the execution of the kernel. 

For example, the following procedure (cf InterFonctions.cal) :

```vhdl
@optimize_c(condition="defined(OPENHEVC_ENABLE) && defined(__SSE4_1__)", name="put_hevc_qpel_pixel_orcc")
procedure put_hevc_qpel_pixel_cal(int(size=16) arg1[64*64], uint(size=2) arg2)
begin
    (...) // Kernel body in CAL
end
``` 

is automatically translated into

```c
static void InterFunctions_put_hevc_qpel_h_cal(i16 arg1[4096], u8 arg2) {
    #if defined(OPENHEVC_ENABLE) && defined(__SSE4_1__)
    put_hevc_qpel_h_orcc(arg1, arg2); // Optimized kernel
    #else
    (...) // Standard kernel
    #endif // defined(OPENHEVC_ENABLE) && defined(__SSE4_1__)
} 
```

As a result, optimized applications stay easily compatible to all backends and platforms.