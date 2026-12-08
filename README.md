<div align="center">

# 42 Piscine Projects

**My solutions from the 42 İstanbul Piscine: Shell, C fundamentals and Rush01.**

![Language](https://img.shields.io/badge/language-C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Shell](https://img.shields.io/badge/shell-bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![School](https://img.shields.io/badge/school-42%20%C4%B0stanbul-000000?style=for-the-badge&logo=42&logoColor=white)
![Norm](https://img.shields.io/badge/norm-42%20Norminette-blue?style=for-the-badge)

</div>

---

## About

The Piscine is the four-week intensive selection bootcamp at 42. There are no teachers and no lectures. You learn through daily projects, peer evaluation and a strict coding standard called the **Norm**. This repository holds my solutions, organized by module.

## Contents

| Module | Topic | Exercises |
|:---|:---|:---:|
| [Shell00](#shell00) | Files, permissions, archives, Git basics | 9 |
| [Shell01](#shell01) | Shell scripting, `find`, environment variables | 5 |
| [C01](#c01) | Pointers and integer arrays | 9 |
| [C02](#c02) | String copying and character checks | 10 |
| [C03](#c03) | String comparison and concatenation | 5 |
| [C04](#c04) | Output and number conversion | 4 |
| [C05](#c05) | Recursion and math functions | 8 |
| [C06](#c06) | Command-line arguments | 4 |
| [C07](#c07) | Dynamic memory allocation | 4 |
| [Rush01](#rush01) | Skyscraper puzzle (team project) | — |

## Repository Structure

```
42-Piscine-Projects/
├── Shell00/   ex00 – ex09 (no ex06)
├── Shell01/   ex01 – ex05
├── C01/       ex00 – ex08
├── C02/       ex00 – ex09
├── C03/       ex00 – ex04
├── C04/       ex00 – ex03
├── C05/       ex00 – ex07
├── C06/       ex00 – ex03
├── C07/       ex00 – ex03
└── rush01/
```

## Build & Test

The C exercises contain only the required functions, so compile them with your own `main`:

```sh
gcc -Wall -Wextra -Werror main.c C02/ex09/ft_strcapitalize.c -o test
./test
```

Exercises that are programs (C06) compile on their own:

```sh
gcc -Wall -Wextra -Werror C06/ex03/ft_sort_params.c -o sort_params
./sort_params banana apple cherry
```

To check the code against the Norm:

```sh
norminette C02/
```

---

## Shell00

| Ex | File | Description |
|:---:|:---|:---|
| 00 | `z` | File containing just `Z`. |
| 01 | `testShell00.tar` | Archive of a file with specific permissions, size and timestamp. |
| 02 | `exo2.tar` | Archive of files and links with exact permissions. |
| 03 | `id_rsa_pub` | Public SSH key. |
| 04 | `midLS` | `ls` command listing files in a specific format. |
| 05 | `git_commit.sh` | Prints the IDs of the last 5 commits. |
| 07 | `b` | File that produces a given diff when patched. |
| 08 | `clean` | Finds and deletes temporary files (`*~`, `#*#`). |
| 09 | `ft_magic` | Magic file that detects a custom file type. |

## Shell01

| Ex | File | Description |
|:---:|:---|:---|
| 01 | `print_groups.sh` | Lists the groups of `$FT_USER`, separated by commas. |
| 02 | `find_sh.sh` | Finds `.sh` files and prints their names without the extension. |
| 03 | `count_files.sh` | Counts files and directories in the current directory. |
| 04 | `MAC.sh` | Prints the machine's MAC addresses. |
| 05 | `"\?$*'MaRViN'*$?\"` | File whose name is made of special characters. |

## C01

| Ex | Function | Description |
|:---:|:---|:---|
| 00 | `ft_ft` | Sets the pointed integer to 42. |
| 01 | `ft_ultimate_ft` | Sets 42 through nine levels of pointers. |
| 02 | `ft_swap` | Swaps two integers. |
| 03 | `ft_div_mod` | Computes the quotient and remainder. |
| 04 | `ft_ultimate_div_mod` | Stores the quotient and remainder in the inputs. |
| 05 | `ft_putstr` | Prints a string. |
| 06 | `ft_strlen` | Returns the length of a string. |
| 07 | `ft_rev_int_tab` | Reverses an integer array. |
| 08 | `ft_sort_int_tab` | Sorts an integer array in ascending order. |

## C02

| Ex | Function | Description |
|:---:|:---|:---|
| 00 | `ft_strcpy` | Copies a string. |
| 01 | `ft_strncpy` | Copies up to `n` characters. |
| 02 | `ft_str_is_alpha` | Checks for letters only. |
| 03 | `ft_str_is_numeric` | Checks for digits only. |
| 04 | `ft_str_is_lowercase` | Checks for lowercase letters only. |
| 05 | `ft_str_is_uppercase` | Checks for uppercase letters only. |
| 06 | `ft_str_is_printable` | Checks for printable characters only. |
| 07 | `ft_strupcase` | Converts a string to uppercase. |
| 08 | `ft_strlowcase` | Converts a string to lowercase. |
| 09 | `ft_strcapitalize` | Capitalizes the first letter of each word. |

## C03

| Ex | Function | Description |
|:---:|:---|:---|
| 00 | `ft_strcmp` | Compares two strings. |
| 01 | `ft_strncmp` | Compares up to `n` characters. |
| 02 | `ft_strcat` | Appends one string to another. |
| 03 | `ft_strncat` | Appends up to `n` characters. |
| 04 | `ft_strstr` | Finds a substring. |

## C04

| Ex | Function | Description |
|:---:|:---|:---|
| 00 | `ft_strlen` | Returns the length of a string. |
| 01 | `ft_putstr` | Prints a string. |
| 02 | `ft_putnbr` | Prints an integer, including `INT_MIN`. |
| 03 | `ft_atoi` | Converts a string to an integer. |

## C05

| Ex | Function | Description |
|:---:|:---|:---|
| 00 | `ft_iterative_factorial` | Factorial using a loop. |
| 01 | `ft_recursive_factorial` | Factorial using recursion. |
| 02 | `ft_iterative_power` | Power using a loop. |
| 03 | `ft_recursive_power` | Power using recursion. |
| 04 | `ft_fibonacci` | Returns the n-th Fibonacci number. |
| 05 | `ft_sqrt` | Returns the integer square root, or 0. |
| 06 | `ft_is_prime` | Checks whether a number is prime. |
| 07 | `ft_find_next_prime` | Returns the next prime number. |

## C06

| Ex | Program | Description |
|:---:|:---|:---|
| 00 | `ft_print_program_name` | Prints the program's name. |
| 01 | `ft_print_params` | Prints each argument on its own line. |
| 02 | `ft_rev_params` | Prints the arguments in reverse order. |
| 03 | `ft_sort_params` | Prints the arguments sorted in ASCII order. |

## C07

| Ex | Function | Description |
|:---:|:---|:---|
| 00 | `ft_strdup` | Returns a newly allocated copy of a string. |
| 01 | `ft_range` | Returns an array of integers from `min` to `max - 1`. |
| 02 | `ft_ultimate_range` | Allocates the range and returns its size. |
| 03 | `ft_strjoin` | Joins strings with a separator. |

## Rush01

A two-day team project: solving the 4×4 **Skyscraper** puzzle from the view clues around the grid. This repository contains `set_clues`, which places the clues around the board.

---

<div align="center">

**Kaan Koç** · 42 İstanbul

</div>
