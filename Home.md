# hysh

## CONTENTS
- [INTRODUCTION](#INTRODUCTION)<br>
- [COMMANDS](#COMMANDS)<br>
- [REQUIREMENTS](#REQUIREMENTS)<br>
- [GETTING STARTED](#GETTING-STARTED)<br>
- [DEVELOPMENT](#DEVELOPMENT)<br>
- [FOR DEVELOPER](#FOR-DEVELOPER)<br>
- [TODO](#TODO)<br>

## INTRODUCTION
It is a simple shell-hysh in linux/unix system.<br>
hysh - version 1.0

## COMMANDS
`hysh` : introduce how to use hysh<br>

`ls` : list files(directories) in the current path<br>
 * -al, -all -la : List long format including hidden files.
 * --help, -h : Show help.

`pwd` : print the name of the current(working) directory<br>

`cd` : change the current working directory<br>

`mkdir` : make a directory<br>
 * -p : If the parent directories don't exist, this command creates them.
 * -C : Make a directory and move to it.
 * --help, -h : Show help.

`rm` : remove files or directories<br>
 * -r : Attempt to remove the file hierarchy(directory) rooted in each file argument. (need to develop)
 * -hd : Hide a file as if it were deleted.
 * -u : Undo remove -hd
 * --help, -h : Show help.

`mv` : moves one or more files or directories from one place to another<br>
 * -C : Move to the directory where a file is moved.
 * --help, -h : Show help.

`cp` : copy a file or a directory from one directory to another<br>
 * -C : Move the directory where has the copied file, after coping source file.
 * -m : copy a file renamed.
 * --help, -h : Show help.

`echo` : output the strings it is being passed as arguments<br>

`cat` : concatenate and print files<br>

`clear` : bring the command line on top of the terminal<br>

`hello` : create a hello.c that prints 'hello world!'<br>
 * -p : create hello.c in a path that user input.
 * -mf <path>: create hello.c with Makefile.
 * --help, -h : Show help.

`history` : list a history that user commanded<br>
 * -mc : It is a macro of executing last <integer> commands by 500 cmds. (need to develop)
 * --help, -h : Show help.

## REQUIREMENTS
 - gcc
 - git
 - linux/unix OS (Ubuntu or macOS)

## GETTING STARTED
1. clone this repository in your working directory.<br>
```
$ git clone https://github.com/hy-kiera/system-programming
```

2. go into `term_project` directory and `make` exe file.<br>
```
$ cd term_project
$ make
```

3. execution hysh!<br>
```
$ ./hysh
```

## DEVELOPMENT
```
term_project
├── Makefile
├── bin
│   ├── README.md
│   ├── cat.c
│   ├── clear.c
│   ├── cp.c
│   ├── echo.c
│   ├── execution.c
│   ├── grep.c
│   ├── hello.c
│   ├── ls.c
│   ├── mkdir.c
│   ├── mv.c
│   ├── pwd.c
│   ├── rm.c
│   └── utils
│       ├── file_size.c
│       └── get_type.c
├── headers
│   ├── cmds.h
│   ├── execute.h
│   └── utils.h
└── hysh.c
```
The main function is in `hysh.c` that gets user input and call `execution()` which is in `bin/execution.c` and does not stop running before `⌃C` user input. In `bin/`, there are several functions of commands: cat, clear, cp, echo, hello, ls, mkdir, mv, pwd, rm, grep(need to develop). There is `execution()` -in `execution.c`- that investigates user input and call the correct command function. The `bin/utils/` directory has some utilities used in command functions. There are headers in `headers/` which connect with command function, exeution, and hysh.
```
             ------             -----------            -----------
            |hysh.c| <-------> |execution.c| -------> ├── cat.c   |
             ------             -----------           ├── clear.c |
                                                      ├── cp.c    |
                                                      ├── echo.c  |
                                                      ├── hello.c |
                                                      ├── ls.c    |
                                                      ├── mkdir.c |
                                                      ├── mv.c    |
                                                      ├── pwd.c   |
                                                      ├── rm.c    |
                                                       -----------
```
The `cd` and the `history` functions are in `hysh.c` file but later they would move into `bin/`.

#### Limit
I had attempted to implement the `exec` family of functions by my own. So I made each functions execute and then `exit()` them after they finished. `exit()`, however, could terminate only its child process and it brought that `cd` could not be reflected to the parent process. As a result, any `cd` could not look like execution. I decided to waive 'quit' by `exit()` and let `hysh` run until user signal `⌃C`.<br>

There is a function of background(&) process, but for the above reason it dose not work well.<br>

Some `warnings` would occur when you compile the file. Please ignore it.

## FOR DEVELOPER

#### Formatting
You should put braces near to parentheses.<br>
DO:
```
int function_name(int param1, char param2){
    // CODE
}
```

You need to use one <space> between every words except a brace which is near to parentheses.<br>
DO NOT:
```
int main(int argc, char *args[]){
    int i;
    for(i=0;i<argc;i++){
        printf("%s\n",args[i]);
    }
}
```

You can write code one line if it possible and it is recommended.<br>
DO:
```
void func(void){
    int a;
    
    a = 0;
    if (a == 0) printf("%d\n", a);
}
```

#### Variable
You should declare variable first and then use it. Variables are using `underbar` format.<br>
DO:
```
void func_name(void){
    int cnt;
    
    cnt++;
}
```

#### Comment
Encourage the use of comments using `//` for code and `/* */` for introduction of function.<br>

#### Indent
I use 4 spaces of indent. DO NOT USE TAB.

## TODO
- [ ] make `rm -r` that removes a directory hierarchy
- [ ] make `history -mc <n>` that is a macro of executing last <integer> commands by 500 commands
- [ ] modify `grep` function
- [ ] implement `pipe` function using FIFO file
- [ ] add some options in `ls`
- [ ] allow background process(&) work well
- [ ] add more commands: ps, kill, etc...