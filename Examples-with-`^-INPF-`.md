Examples with `^<INPF>`
=======================

This self-contained example appends the line "   42meters" then modifies that line dividing the distance by 4:

`q -ni'n,A,^*<SGT>^*NU^*D^*<S1>^*N^*@^Jn13000 4^J^<PSHF 0>a^J   42meters^J^[m1^J^<INPF>^ND^N^A^<POPN>^<DIVF>^<POPF 1>^E^ND^N^<13001>^J'`

Run it:

`14:33:12$ q -ni'n,A,^*<SGT>^*NU^*D^*<S1>^*N^*@^Jn13000 4^J^<PSHF 0>a^J42m^J^[m1^J^<INPF>^ND^N^A^<POPN>^<DIVF>^<POPF 1>^E^ND^N^<13001>^J'`

`Type H for help`  
`Noted screen dimensions 88 x 99`  
`> fi n,A,^*<SGT>^*NU^*D^*<S1>^*N^*@^Jn13000 4^J^<PSHF 0>a^J   42m^J^[m1^J^<INPF>^ND^N^A^<POPN>^<DIVF>^<POPF 1>^E^ND^N^<13001>^J`  
`> n,A,^<SGT>^NU^D^<S1>^N^@`  
`> n 13000 4`  
`> a`  
`     1    42m`  
`> m 1`  
`     1    10.5m`  
`> `  

Observe what macros are created:

`> n -`  
`^A : ^<SGT>^NU^D^<S1>^N^@`  
`13000 4.00000000000000000e+00 4`  
`13001 1.05000000000000000e+01 10.5`  
`>`  

Finish (explanation to follow):

`> q`  
`file modified since last b-backup/s-save, ok to quit (y,n,Cr [n])? y`  
`14:38:09$` 
 
Explanation
-----------

`q  - start Q`  
`-n - don't look for .qrc`  
` i - initial command definition follows`  
`n,A,^*<SGT>^*NU^*D^*<S1>^*N^*@^L`  
`  - Define macro 001 (^A). This macro issues ^D (delete char) the number of`  
`  times that is in R (which is left at zero)`  
`  n  - Newmacro`  
`  A  - macro ^A (001)`  
`  ^* - All uparrows in the macro definition have to be escaped with a following asterisk,`  
`       since the macro definition is being done inside a macro.`  
`       (Q implements the -i option by generating an fi (immediate macro) command`  
`       implementing the -i option argument).`  
`       The rest of N A is described as if as shown by n- above`  
`  <SGT> - skip nect 2 macro chars if R > 0`  
`  ^NU   - return from macro (i.e. if R == 0)`  
`  ^D    - delete character at cursor`  
`  ^<S1> - subtract 1 from R`  
`  ^N^@  - jump to start of macro 000 (the current macro)`  
`^J         - newline to end N command`  


