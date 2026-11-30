# C Programming Quiz – Questions and Answers

| Quiz | No. | Question | Answer |
| --- | ---: | --- | --- |
| Ch.01 | 1 | What translates high-level C   code into machine language?                                         | Compiler                                                 |
| Ch.01 | 2 | What is the process of finding   and fixing errors in a program called?                            | Debugging                                                |
| Ch.01 | 3 | Which function starts execution   in every C program?                                              | main()                                                   |
| Ch.01 | 4 | Machine language is written   using which symbols?                                                 | Binary ( 0 and 1 )                                       |
| Ch.01 | 5 | A step-by-step procedure to   solve a problem is called a/an \_\_\_.                               | Algorithm                                                |
| Ch.01 | 6 | Which is NOT a common way to   describe an algorithm?                                              | Binary machine code                                      |
| Ch.01 | 7 | Programs are stored in \_\_\_.                                                                     | Main memory                                              |
| Ch.01 | 8 | Which language can a computer's   CPU execute directly?                                            | Machine language                                         |
|  Ch.02-03| 1 | Put in order: Design -> ?   -> Compile -> Link -> Run                                              | Write Source Code                                        |
|  Ch.02-03| 2 | What does a compiler produce   from your .c source file?                                           | An object file                                           |
|  Ch.02-03| 3 | What kind of error is a missing   semicolon?                                                       | Compile (syntax) error                                   |
|  Ch.02-03| 4 | Which symbol starts a   single-line comment in C?                                                  | //                                                       |
|  Ch.02-03| 5 | Which function is used to print   output to the screen?                                            | printf()                                                 |
|  Ch.02-03| 6 | Why does scanf("%d",   &x) need the & symbol?                                                      | It needs the memory address of x                         |
|  Ch.02-03| 7 | Which is a VALID C variable   name?                                                                | total_2                                                  |
|  Ch.02-03| 8 | What tool lets you write,   compile, run, and debug code in one place?                             | An IDE                                                   |
|  Ch.04  | 1 | Which operator tells you the   size (in bytes) of a data type?                                     | sizeof()                                                 |
|  Ch.04  | 2 | Which format specifier matches a   double in scanf?                                                | %lf                                                      |
|  Ch.04  | 3 | In C, the character 'A' is   internally stored as 65, then character 'B' is stored as which value? | 66                                                       |
|  Ch.04  | 4 | What happens when a value   exceeds a type's maximum range?                                        | Overflow                                                 |
|  Ch.04  | 5 | Which escape sequence represents   a newline?                                                      | \n                                                       |
|  Ch.04  | 6 | An unsigned int cannot store   which kind of value?                                                | Negative numbers                                         |
|  Ch.04  | 7 | Why prefer a symbolic constant   (#define) over a 'magic number'?                                  | Easier to read and change in one   place                 |
|  Ch.04  | 8 | Negative integers are commonly   represented in C using...                                         | Two's complement                                         |
|  Ch.05  | 1 | What is the value of 7 / 4 in C,   if both are int?                                                | 1                                                        |
|  Ch.05  | 2 | What operator gives the   remainder of a division?                                                 | %                                                        |
|  Ch.05  | 3 | What is the value of x after:   int x=5; x++;                                                      | 6                                                        |
|  Ch.05  | 4 | Which operator checks if two   values are equal?                                                   | #NAME?                                                   |
|  Ch.05  | 5 | Which logical operator only   needs ONE side to be true?                                           | \|\| (OR)                                                |
|  Ch.05  | 6 | In short-circuit evaluation, if   the left side of && is false, C...                               | Skips evaluating the right side                          |
|  Ch.05  | 7 | What does the ternary operator   (a > b ? a : b) do?                                               | Returns a if true, else b                                |
|  Ch.05  | 8 | Converting an int to a double   automatically is called...                                         | Automatic (implicit) type   conversion                   |
|  Ch.06  | 1 | Which keyword starts a   conditional decision in C?                                                | if                                                       |
|  Ch.06  | 2 | What happens if the   "if" condition is false in an "if-else" statement?                           | The else block runs                                      |
|  Ch.06  | 3 | What is "else if" used   for?                                                                      | To check another condition                               |
|  Ch.06  | 4 | Which is required after each   'case' in a "switch" (to avoid fall-through)?                       | break;                                                   |
|  Ch.06  | 5 | What does the 'default' label in   a "switch" do?                                                  | Runs when no case matches                                |
|  Ch.06  | 6 | "switch" statements in   C can only test which kind of values?                                     | Integer or char (constant   expressions)                 |
|  Ch.06  | 7 | Compared to "if-else",   when is "switch" usually clearer?                                         | Many discrete matches on one   variable                  |
|  Ch.06  | 8 | Why is "goto"   generally discouraged in modern C code?                                            | It can make control flow hard to   follow                |
|  Ch.07  | 1 | Which statement runs its body at   least once, even if the condition is false?                     | do-while                                                 |
|  Ch.07  | 2 | In for(int i=0; i<5; i++),   when is i<5 checked?                                                  | Before each iteration                                    |
|  Ch.07  | 3 | What does 'break' do inside a   loop?                                                              | Exits the loop immediately                               |
|  Ch.07  | 4 | What does 'continue' do inside a   loop?                                                           | Skips to the next iteration                              |
|  Ch.07  | 5 | A loop that never becomes false   and has no break is called...                                    | An infinite loop                                         |
|  Ch.07  | 6 | In for(i=0; i<5; i++), which   part runs exactly ONCE?                                             | i=0 (initialization)                                     |
|  Ch.07  | 7 | In nested loops, the inner loop   finishes...                                                      | Completely, for each pass of the   outer loop            |
|  Ch.07  | 8 | Which loop is best when the   number of repetitions is known in advance?                           | for                                                      |
|  Ch.08-09| 1 | What is the main benefit of   writing functions?                                                   | Reusable, organized, less   duplicated code              |
|  Ch.08-09| 2 | In C, how many values can a   function return?                                                     | At most one                                              |
|  Ch.08-09| 3 | C passes arguments to functions   using which method?                                              | Call by value (a copy)                                   |
|  Ch.08-09| 4 | Where is a local variable   created?                                                               | Inside the block/function where   declared               |
|  Ch.08-09| 5 | What is the default initial   value of a global variable?                                          | 0                                                        |
|  Ch.08-09| 6 | Which keyword ends a function   and sends a value back to the caller? (\_\_\_\_\_)                 | return                                                   |
|  Ch.08-09| 7 | What do we call a function that   calls itself?                                                    | Recursive function                                       |
|  Ch.08-09| 8 | A function with no parameters   should be declared with which keyword inside ()?                   | void                                                     |
|  Ch.10 | 1 | What is the index of the FIRST   element of an array in C?                                         | 0                                                        |
|  Ch.10 | 2 | For int arr[5], what is the LAST   valid index?                                                    | 4                                                        |
|  Ch.10 | 3 | What must the size of an array   be in C?                                                          | A constant                                               |
|  Ch.10 | 4 | Which of the following correctly   copies the contents of array b into array a?                    | A loop copying each element                              |
|  Ch.10 | 5 | int a[5] = {1, 2};  What are the values of a[2], a[3] and a[4]?                                    | 0, 0, 0                                                  |
|  Ch.10 | 6 | int a[10];    sizeof(a) / sizeof(a[0])  gives the number of elements: (\_\_\_\_\_).                | 10                                                       |
|  Ch.10 | 7 | When an array is passed to a   function, what is actually passed? (\_\_\_\_\_)                     | The address of its first element                         |
|  Ch.10 | 8 | Which is an INCORRECT use of   arrays?                                                             | int a[]={1,2,3};   a[3]=4;                               |
|  Ch.11 | 1 | What does a pointer variable   store?                                                              | A memory address                                         |
|  Ch.11 | 2 | Which operator gets the address   of a variable?                                                   | &                                                        |
|  Ch.11 | 3 | Which operator dereferences a   pointer (gets the value it points to)?                             | \*                                                       |
|  Ch.11 | 4 | int \*p = NULL; What does this   mean?                                                             | p points to nothing                                      |
|  Ch.11 | 5 | To let a function modify the   caller's variable, C uses...                                        | Pointers (call by reference)                             |
|  Ch.11 | 6 | For an array a[], what is   equivalent to a[2]?                                                    | \*(a + 2)                                                |
|  Ch.11 | 7 | Why is it dangerous to return   the address of a local variable?                                   | The local variable is destroyed   when the function ends |
|  Ch.11 | 8 | What does p + 1 mean when p is   an int pointer?                                                   | Move by sizeof(int) bytes                                |
|  Ch.12 | 1 | What character marks the end of   a C string?                                                      | '\0' (NULL character)                                    |
|  Ch.12 | 2 | How is a string actually stored   in C?                                                            | As an array of char                                      |
|  Ch.12 | 3 | Which function returns the   length of a string (not counting '\0')?                               | strlen()                                                 |
|  Ch.12 | 4 | Which function copies one string   into another?                                                   | strcpy()                                                 |
|  Ch.12 | 5 | strcmp(s1, s2) returns 0 when...                                                                   | The strings are equal                                    |
|  Ch.12 | 6 | 'A' and "A" in C   are...                                                                          | Different: a char vs. a string                           |
|  Ch.12 | 7 | A char name[5] can safely store   a string of at most how many letters?                            | 4                                                        |
|  Ch.12 | 8 | Which function splits a string   into tokens using a delimiter?                                    | strtok()                                                 |
|  Ch.13 | 1 | What is the main purpose of a   structure in C?                                                    | Group different-typed variables   together               |
|  Ch.13 | 2 | Which operator accesses a member   of a struct VARIABLE?                                           | .                                                        |
|  Ch.13 | 3 | Which operator accesses a member   through a struct POINTER?                                       | ->                                                       |
|  Ch.13 | 4 | p->number is equivalent to   which expression?                                                     | (\*p).number                                             |
|  Ch.13 | 5 | Can we compare two structures   using ==?                                                          | No, compare members individually                         |
|  Ch.13 | 6 | Can we assign one struct   variable to another using =?                                            | Yes, the whole struct is copied                          |
|  Ch.13 | 7 | What does typedef do?                                                                              | Creates an alias (new name) for   a type                 |
|  Ch.13 | 8 | In an array of structs,   list[2].grade refers to...                                               | The grade member of the 3rd   element                    |
|  Ch.15 | 1 | Which function opens a file in   C?                                                                | fopen()                                                  |
|  Ch.15 | 2 | What should you ALWAYS check   after calling fopen()?                                              | Whether it returned NULL                                 |
|  Ch.15 | 3 | Which file mode ERASES existing   file content?                                                    | "w"                                                      |
|  Ch.15 | 4 | Which mode adds new data to the   END without erasing old data?                                    | "a"                                                      |
|  Ch.15 | 5 | Choose the INCORRECT statement   about files.                                                      | Binary files store data as ASCII   text                  |
|  Ch.15 | 6 | Which function closes an open   file?                                                              | fclose()                                                 |
|  Ch.15 | 7 | fgetc() returns which special   value at end of file?                                              | EOF                                                      |
|  Ch.15 | 8 | fprintf(fp, ...) is most similar   to which function?                                              | printf()                                                 |
