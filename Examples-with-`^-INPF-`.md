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
`&nbsp;-n - don't look for .qrc`  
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
`n13000 4^J - define macro 13000 (floating memory location 0) to be 4. (Later, we want to divide by 4)`  
`^<PSHF 0>  - push the contents of floating memory location 0 to F`  
`a^J     - Append (command)`  
`   42meters^J - 1st appended line is 3 spaces + string "42meters"`  
`^[      - Escape character (ends appending)`  
`m1^J    - Modify line 1`  
`^<INPF> - push next value on line to F ******************************`  
`^ND^N^A - subroutine call of ^A macro:`  
`  ^ND   - push subroutine return link (for popping by ^NU) (D=Down; U=Up)`  
`  ^N^A  - Jump to start of ^A macro`  
`^<POPN> - discard (POP to Nowhere) R (will now be zero, and inputted number will be deleted from line)`  
`^<DIVF> - do floating point divide (by 4, as we pushed earlier)`  
`^<POPF 1> - pop F to floating memory location 1`  
`^E - insert (characters to current line)`  
`^ND^N^<13001> - obtain the value of floating memory location 1 by calling it as a macro.`  
`                The format is Q's default, since we didn't set it ourselves (by redefining macro 4007 (see "h pm"))`  
`^J - end of initial command.`  
`     Q implements this by prepending "fi " (define immediate macro) which needs this ^J to make it be obeyed`  

Quick pipe example
------------------

`15:33:33$ echo 99.9km|q -ni'n,A,^*<SGT>^*NU^*D^*<S1>^*N^*@^Jn13000 4^J^<PSHF 0>m1^J^<INPF>^ND^N^A^<POPN>^<DIVF>^<POPF 1>^E^ND^N^<13001>^J'|cat`  
`24.975km`  
`15:34:26$ `  

You can try this with some value other than 99.9 (ints work fine too)  
N.B there is a space between `PSHF` and `0` in the line wrap above




