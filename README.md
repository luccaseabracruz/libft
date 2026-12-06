*This project has been created as part of the 42 curriculum by lseabra-*

# libft

## Description

**libft** is a static C library (`libft.a`) that rewrites a set of functions
from the standard C library, adds extra string and memory utilities, and
implements a generic linked list. It was the first project of my Common Core at
42 Porto.

At 42, each project lists the exact external functions you are allowed to use,
and most of the libc is not on that list. Your own libft takes its place, and
every later C project is built on top of it. That makes libft more than an
exercise: it is the foundation of everything that follows, so it has to be
reliable. A bug here becomes a bug in every project that links it.

This repository is the library I kept using and extending throughout the C
projects of the Common Core. It is the base of my **push_swap**, **pipex**,
**fdf** and **minishell**. (philosophers does not allow libft, so I
copied only the helpers it needed.) My [ft_printf](https://github.com/luccaseabracruz/ft_printf)
and [get_next_line](https://github.com/luccaseabracruz/get_next_line) were
**added later**, in July 2025, so a single library and a single header give
access to all of it.

| | |
|---|---|
| **Developed** | 8–18 April 2025 (Makefile and `ft_calloc` fixes in May 2025) |
| **Grade** | 125/100 (mandatory + bonus), first attempt |
| **Later additions** | ft_printf and get_next_line (July 2025), `ft_atoi_base` (August 2025), `ft_split_multi` (October 2025) |

### Key Concepts

- **Memory management**: `malloc`/`free`, freeing everything on allocation
  failure, no leaks (checked with Valgrind).
- **Pointers**: raw memory through `void *`, overlapping copies
  (`ft_memmove`), pointers to pointers (`t_list **`).
- **Function pointers**: `ft_strmapi`, `ft_striteri` and the `ft_lst*`
  functions take a function as a parameter.
- **Exact libc behavior**: return values and edge cases matched against the
  original functions.
- **Build automation**: a Makefile that builds a static library without
  relinking and keeps object files out of the source tree.

## Functions

### Part 1: libc functions

| Function | Description |
|---|---|
| `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint` | Character classification |
| `ft_toupper`, `ft_tolower` | Character case conversion |
| `ft_strlen` | Length of a string |
| `ft_strlcpy`, `ft_strlcat` | Size-bounded string copy and concatenation (BSD) |
| `ft_strchr`, `ft_strrchr` | First / last occurrence of a character |
| `ft_strncmp` | Compare up to `n` characters |
| `ft_strnstr` | Find a substring within `len` characters |
| `ft_memset`, `ft_bzero` | Fill memory with a byte / with zeros |
| `ft_memcpy`, `ft_memmove` | Copy memory (`ft_memmove` handles overlap) |
| `ft_memchr`, `ft_memcmp` | Search / compare memory |
| `ft_atoi` | String to `int` |
| `ft_calloc` | Zeroed allocation, protected against `nmemb * size` overflow |
| `ft_strdup` | Allocated copy of a string |

### Part 2: additional functions

| Function | Description |
|---|---|
| `ft_substr` | Allocated substring |
| `ft_strjoin` | Allocated concatenation of two strings |
| `ft_strtrim` | Remove a set of characters from both ends |
| `ft_split` | Split a string by a delimiter into a NULL-terminated array |
| `ft_itoa` | `int` to allocated string |
| `ft_strmapi`, `ft_striteri` | Apply a function to each character (new string / in place) |
| `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd` | Write to a file descriptor |

### Bonus: linked list

```c
typedef struct s_list
{
	void			*content;
	struct s_list	*next;
}					t_list;
```

| Function | Description |
|---|---|
| `ft_lstnew` | Create a node |
| `ft_lstadd_front`, `ft_lstadd_back` | Add a node at the beginning / end |
| `ft_lstsize`, `ft_lstlast` | Count nodes / get the last node |
| `ft_lstdelone`, `ft_lstclear` | Free one node / the whole list |
| `ft_lstiter` | Apply a function to each node's content |
| `ft_lstmap` | Build a new list by applying a function to each content |

### Added later

| Function | Added | Description |
|---|---|---|
| `ft_printf` | July 2025 | My [ft_printf](https://github.com/luccaseabracruz/ft_printf): `%c %s %p %d %i %u %x %X %%` |
| `get_next_line` | July 2025 | My [get_next_line](https://github.com/luccaseabracruz/get_next_line): reads a file one line per call |
| `get_next_line_bonus` | July 2025 | Bonus version, handles several file descriptors at once |
| `ft_atoi_base` | August 2025 | String in any base to `int`. Written for fdf's hexadecimal colors |
| `ft_split_multi` | October 2025 | Split on any character of a separator set |

## Instructions

### Compilation

```bash
make          # libft.a: Part 1 + Part 2 + ft_printf + get_next_line
make bonus    # adds the linked-list functions and get_next_line_bonus
```

**Clean commands:**
- `make clean`: remove the `build/` directory with the object files
- `make fclean`: also remove `libft.a`
- `make re`: rebuild from scratch

All sources compile with `-Wall -Wextra -Werror`.

### Usage

Include `libft.h`, which also includes the ft_printf and get_next_line
headers, and link the library:

```c
#include "libft.h"

int	main(void)
{
	char	**words;
	int		i;

	words = ft_split("libft is the base", ' ');
	i = 0;
	while (words && words[i])
	{
		ft_printf("%d: %s\n", i, words[i]);
		free(words[i++]);
	}
	free(words);
	return (0);
}
```

```bash
cc -Wall -Wextra -Werror -Iincludes main.c -L. -lft && ./a.out
```

To use it inside another project, keep libft in a subfolder, build it from the
project's Makefile with `make -C libft`, and link with `-Ilibft/includes
-Llibft -lft`.

## What I learned about Make

libft was my first Makefile, and I enjoyed it a lot. Automating the build made
me feel more in control: I knew exactly what was compiled, from which files and
with which flags. These are the techniques it uses, with the real lines from
the [Makefile](Makefile).

**Targets, prerequisites and incremental builds.** A rule says what a file
depends on. Make compares timestamps and only rebuilds what is out of date, so
editing one function recompiles one file.

```make
$(NAME): $(OBJS)
	@$(AR) $(NAME) $(OBJS)
```

**Pattern rules and automatic variables.** One rule compiles every `.c` into
its `.o`: `$<` is the source file and `$@` is the target.

```make
$(BUILD_PATH)/%.o: %.c | $(BUILD_PATH)
	@$(CC) $(CFLAGS) $(LFLAGS) -c $< -o $@
```

**A separate `build/` directory.** Object files go to `build/` instead of
sitting next to the sources, so `make clean` is a single `rm -rf build`. The
`| $(BUILD_PATH)` above is an **order-only prerequisite**: the directory must
exist before compiling, but its timestamp changing (which happens every time a
file is added to it) does not force a recompile. This was not required by
the subject, but I liked keeping the repository clean.

```make
$(BUILD_PATH):
	@$(MKDIR_P) $(BUILD_PATH)
```

**Finding sources with `vpath`.** Sources live in subfolders (`srcs/`,
`srcs/bonus/`, `srcs/ft_printf/`, `srcs/get_next_line/`), but the objects all
go to `build/`. `vpath` tells Make where to look for a `.c` file, and
`notdir` strips the folder from the object name.

```make
vpath %.c $(SRCS_PATH) $(BONUS_SRCS_PATH) $(FT_PRINTF_SRCS_PATH) $(GNL_SRCS_PATH)
OBJS = $(addprefix $(BUILD_PATH)/, $(notdir $(SRCS:.c=.o)) ...)
```

**No relinking on `make bonus`.** `bonus` is not a file, so a rule like
`bonus: $(BONUS_OBJS)` would rebuild the archive every time. 42 evaluators
check for this. The fix is a marker file: the archive is only rebuilt when an
object is newer than `.bonus`.

```make
bonus: $(BONUS_MARK)

$(BONUS_MARK): $(OBJS) $(BONUS_OBJS) | $(BUILD_PATH)
	@$(AR) $(NAME) $(OBJS) $(BONUS_OBJS)
	@$(TCH) $(BONUS_MARK)
```

**Static libraries with `ar`.** A `.a` file is an archive of object files. At
link time, the linker copies only the objects that the program actually uses.
`ar rcs` inserts or replaces (`r`) the objects, creates the archive if needed
(`c`), and writes an index of its symbols (`s`).

**`.PHONY`.** `all`, `clean`, `fclean`, `re` and `bonus` are declared phony,
so a file with one of those names can never stop the rule from running.

## History

I wrote libft in April 2025, right after the Piscine, one function per commit.
Each function was compared against libc in a test `main()`, checked with
Valgrind, and tested with francinette. `ft_split` was the hardest part because
every allocation failure has to free what was already allocated. After the
defense, the library kept growing with the projects that used it: ft_printf and
get_next_line in July 2025, `ft_atoi_base` for fdf, the `ft_split_multi`
helper, and a folder restructure in 2026.

The full story is in [PROJECT_HISTORY.md](PROJECT_HISTORY.md).

## Resources

### References

- Linux man pages for each function: `man 3 strlcpy`, `man 3 memmove`, etc.
- [GNU Make Manual](https://www.gnu.org/software/make/manual/make.html),
  especially *Pattern Rules*, *Automatic Variables*, *Types of
  Prerequisites* and *vpath*
- [francinette](https://github.com/xicodomingues/francinette): testing
  framework for 42 projects (`paco`)
- [Valgrind Quick Start](https://valgrind.org/docs/manual/quick-start.html)

### AI Usage

The code was written without AI assistance. AI was used as a tutor to explain
C standard functions behavior and later to help draft this README and `PROJECT_HISTORY.md`.
