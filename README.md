# CPP Module 00: Namespaces, classes, member functions, iostreams

Part of the **42 C++ modules**: every exercise is written in **C++98** and compiled with `-Wall -Wextra -Werror -std=c++98`.

The first C++ module: getting comfortable with classes, member functions, initialization lists, `static` and `const` members, and standard input/output streams.

## Exercises

| Exercise | Program | What it does |
|---|---|---|
| `ex00` | `megaphone` | Prints its arguments in uppercase, or a default noise when called with none. |
| `ex01` | `phonebook` | An interactive phone book with `ADD`, `SEARCH` and `EXIT`. Keeps the 8 most recent contacts, replacing the oldest, and prints them in a fixed-width, right-aligned table. |
| `ex02` | `newlog` | Rebuilds the missing `Account.cpp` from its header and a log file, so the provided test produces the same output. |

## Build and run

Each exercise has its own `Makefile`:

```bash
cd ex00 && make && ./megaphone "shh... I think the students are asleep..." && cd ..
cd ex01 && make && ./phonebook && cd ..
cd ex02 && make && ./newlog && cd ..
```

`make clean`, `make fclean` and `make re` are available in every exercise.
