# hysh
version 1.0

## INTRODUCTION
It is a simple shell-hysh in linux/unix system.

## COMMANDS
`hysh` : introduce how to use hysh
`ls` : list files(directories) in the current path<br>
`pwd` : print the name of the current(working) directory<br>
`cd` : change the current working directory<br>
`mkdir` : make a directory<br>
`rm` : remove files or directories<br>
`mv` : moves one or more files or directories from one place to another<br>
`cp` : copy a file or a directory from one directory to another<br>
`echo` : output the strings it is being passed as arguments<br>
`cat` : concatenate and print files<br>
`clear` : bring the command line on top of the terminal<br>
`hello` : create a hello.c that prints 'hello world!'<br>
`history` : list a history that user commanded<br>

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
                            ------          -----------           -----------
                           |hysh.c|------- |execution.c| --------├── cat.c   |
                            ------          -----------          ├── clear.c |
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