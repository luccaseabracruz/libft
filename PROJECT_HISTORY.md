# libft: Project History

> libft was developed between **8 and 18 April 2025**, with Makefile and
> `ft_calloc` fixes in **May 2025**. Grade: **125/100** (mandatory + bonus),
> passed on the first attempt.
>
> It was the first project of my 42 Porto Common Core, followed by
> [ft_printf](https://github.com/luccaseabracruz/ft_printf) and
> [get_next_line](https://github.com/luccaseabracruz/get_next_line). Both were
> later merged into this library.

## The Story

I started the Common Core in April 2025, right after the Piscine. libft was the
first project, and it was overwhelming for everyone. Pointers, dynamic memory
allocation, memory leaks, Makefiles and static libraries all arrived in the same
project. We had just been accepted into the school after a hard Piscine, and we
used that energy to stick together: my peers and I spent a lot of time
explaining things to each other, comparing approaches and helping each other
get unstuck.

The goal of libft is to rewrite a set of standard C library functions, plus
some extra utilities, and package them as a static library. That library
matters for more than this one project. At 42, every project lists the exact
external functions you are allowed to use, and most of the libc is not on that
list. **Your own libft replaces it.** Every C project that comes after it builds
on the functions written here, so a bug in libft follows you into every one of
them. I knew from the start that I had to be careful and responsible with this
code.

### Understanding libc, one function at a time

The hardest part at the beginning was not writing code. It was understanding
exactly what each libc function does: what `strlcat` returns when the
destination is already full, what `memmove` does when source and destination
overlap, how `atoi` treats whitespace and signs, what `calloc` should do when
`nmemb * size` overflows. I read the man pages and worked one function at a
time, with one function per commit. You can see that rhythm in the history,
from `ft_isalpha` on 8 April to `ft_lstmap` on 18 April.

For each function I wrote a test `main()` that called my version and the libc
version side by side with the same inputs, and compared the results. Some of
those test mains are still at the bottom of the source files, commented out.
`ft_strlcpy.c`, for example, compares against `strlcpy` from `<bsd/string.h>`.
I ran the tests through **Valgrind** to catch leaks and invalid accesses. I
also used [francinette](https://github.com/xicodomingues/francinette) (run
with the `paco` command), a testing framework from the 42 community that
throws many edge cases at every function.

When the functions were done, I went back on 18 April and wrote a
documentation comment for every one of them, and added more tests where I
found gaps. Writing down what each function does, its parameters and its
return value forced me to check that I understood it, not just that it passed
the tests.

### ft_split, the hardest function

`ft_split` was the hardest function of the project. It splits a string by a
delimiter and returns a NULL-terminated array of new strings. That means
several allocations in one function: one for the array and one for each word.
The real challenge was the failure case. If the allocation of the fifth word
fails, the four words already allocated and the array itself must be freed
before returning `NULL`, or the function leaks memory. I solved it with a
`free_arr` helper that frees everything allocated up to the failing position.
`ft_split` taught me that handling every malloc failure is part of the
function, not an extra.

### The bonus: linked lists

The bonus asked for a set of functions working on a generic linked list
(`t_list`, whose `content` is a `void *`). This was where pointers to pointers
(`t_list **lst`) and function pointers (`void (*del)(void *)`) became real for
me. `ft_lstclear` must free every node and its content through the `del`
function and leave the caller's pointer set to `NULL`. `ft_lstmap` builds a new
list, and if any allocation fails it must clear everything it built before
returning.

### Make and my first static library

libft was also my first contact with Make, and I really enjoyed it. Building a
static library (`libft.a`) with a Makefile made me feel safer and more in
control. The automation removed manual steps, and I always knew what was built,
from which files, and with which flags.

My first Makefile worked, but it relinked: running `make bonus` twice rebuilt
the library every time, and 42 evaluators check for that. On 7 May 2025 I fixed
it with a `.bonus` marker file, so Make only rebuilds the bonus when its object
files actually change. A week later I moved all object files into a `build/`
directory to keep the repository clean. That was a detail nobody asked for,
but I liked doing it. The Makefile section of the [README](README.md#what-i-learned-about-make)
explains these techniques with the real rules.

On 15 May 2025 I added overflow protection to `ft_calloc`. If
`nmemb * size` would overflow `SIZE_MAX`, the function now returns `NULL`
instead of allocating a smaller block than requested.

### The defense

Peer evaluations at 42 are rigorous, and evaluators want you to feel it. They
tried to break my functions with overflows, underflows, NULL pointers and
Valgrind, and asked me to explain the logic of every file. You have to own your
code: knowing that it works is not enough, you have to know *why*. libft was
the trial by fire, and it passed on the first attempt with the full bonus
(125).

### A library that kept growing

After the defense, libft became my toolbox for every C project that followed.

- **July 2025**: I merged my [ft_printf](https://github.com/luccaseabracruz/ft_printf)
  and [get_next_line](https://github.com/luccaseabracruz/get_next_line) into
  libft, so later projects could print formatted output and read files line by
  line by linking a single library. Because both the mandatory and bonus
  versions of get_next_line are in the same archive, their helper functions have
  distinct names (`get_next_line` / `get_next_line_bonus`), and `libft.h`
  includes the ft_printf and get_next_line headers. One include gives access to
  everything.
- **August 2025**: `ft_atoi_base` was added for **fdf**, to read map colors
  written in hexadecimal (`0xFF0000`).
- **October 2025**: I added `ft_split_multi`, a helper that splits a string on
  any character from a set of separators instead of a single one.
- **May 2026**: I reorganized the repository for my portfolio. Sources moved
  into `srcs/`, `srcs/bonus/`, `srcs/ft_printf/` and `srcs/get_next_line/`,
  headers into `includes/`, and the Makefile uses `vpath` to find them.

This library is the base of my push_swap, pipex, fdf and minishell.
philosophers is the exception: libft is not allowed in that project, so I
copied only the small helpers it needed. I have now finished the C projects of
the Common Core and moved on to the C++ modules, and almost everything I built
in C started here.

## How The Project Took Shape

1. **8 April 2025**: Makefile, `libft.h` and the character checks
   (`ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`).
2. **9–10 April**: memory and string functions (`ft_strlen`, `ft_memset`,
   `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_strlcpy`, `ft_strlcat`,
   `ft_toupper`, `ft_tolower`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`,
   `ft_memchr`, `ft_memcmp`).
3. **11 April**: `ft_strnstr`, `ft_atoi`, then the first functions that
   allocate memory: `ft_calloc`, `ft_strdup`, `ft_substr`, `ft_strjoin`,
   `ft_strtrim`.
4. **15 April**: `ft_split`, `ft_itoa`, `ft_strmapi`, `ft_striteri` and the
   output functions `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`,
   `ft_putnbr_fd`.
5. **16–18 April**: the linked-list bonus, from `ft_lstnew` to `ft_lstmap`.
6. **18 April**: documentation for every function and more tests.
7. **7 May**: relink fix for `make bonus` with a `.bonus` marker file.
8. **14–15 May**: object files moved to `build/`; overflow protection in
   `ft_calloc`.
9. **10 July**: ft_printf and get_next_line merged into the library.
10. **27 August / 15 October**: `ft_atoi_base` for fdf and the
    `ft_split_multi` helper.
11. **May 2026**: folder restructure and Makefile cleanup for the portfolio.
