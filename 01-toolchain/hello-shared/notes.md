# Build notes

## Toolchain used

Bootlin AArch64 cross-toolchain `aarch64--glibc--stable-2026.08-1`
(gcc 15.3.0, binutils 2.45.1, glibc 2.44), prefix `aarch64-linux-`.
Downloaded/extracted toolchain root: `aarch64--glibc--stable-2026.08-1/`
(sibling of `hello-shared/` in the project root).

## Build command

```bash
export CROSS_COMPILE=aarch64-linux-
export PATH="<path-to>/aarch64--glibc--stable-2026.08-1/bin:$PATH"

make clean
make
```

The Makefile reads `CROSS_COMPILE` (default empty, so it builds for the
host if unset) and sets `CC = $(CROSS_COMPILE)gcc` — no host gcc path is
hardcoded anywhere in the rules.

## Problems solved

- **Host-baked toolchain path.** An earlier version of the Makefile
  hardcoded the toolchain's absolute path on this machine
  (`TOOLCHAIN="/home/.../aarch64--glibc--stable-2026.08-1"`,
  `CC = "$(TOOLCHAIN)/bin/aarch64-linux-gcc"`). That breaks on any other
  machine (including an automated grader) that doesn't have the toolchain
  at that exact path. Fixed by switching to the standard `CROSS_COMPILE`
  convention (`CC = $(CROSS_COMPILE)gcc`) and selecting the toolchain via
  `PATH`/`CROSS_COMPILE` at build time instead of inside the Makefile.
- **`printf` became `puts`.** `message.c` calls `printf(...)` with a
  format string that has no conversion specifiers, so gcc constant-folds
  it to a `puts()` call at `-O` (even default `-O0` here still emits
  `puts`, since this is a compiler builtin-function substitution, not an
  optimization-level-gated one). This is expected and does not change
  observable behavior — see the "C output routine" section below.

## ELF inspection

Full raw output of every command below is saved in `readelf_output.txt`.
Only the relevant lines are excerpted here.

Tools used (from the Bootlin cross-toolchain, not the host's):

```
TOOLCHAIN=.../aarch64--glibc--stable-2026.08-1
READELF=$TOOLCHAIN/bin/aarch64-linux-readelf
NM=$TOOLCHAIN/bin/aarch64-linux-nm
```

## Which NEEDED entry in `hello` records its dependency on the library?

```
$ readelf -d hello | grep NEEDED
 0x0000000000000001 (NEEDED)  Shared library: [libmessage.so]
 0x0000000000000001 (NEEDED)  Shared library: [libc.so.6]
```

The `NEEDED libmessage.so` entry is the one recorded by the dynamic linker
to know it must load that library before `hello` can run.

## Where is `print_message` undefined, and where is it defined?

```
$ nm -D hello | grep print_message
                 U print_message
```
`U` = undefined in `hello`'s dynamic symbol table — `hello` only calls it,
it doesn't implement it.

```
$ nm -D libmessage.so | grep print_message
00000000000005c4 T print_message
```
`T` = defined, in the text (code) section of `libmessage.so`, at that
address. The dynamic loader resolves `hello`'s undefined reference to this
definition at load time.

## Which library supplies the C output routine used by `message.c`?

```
$ nm -D libmessage.so | grep ' U '
                 U puts@GLIBC_2.17
```

`message.c` calls `printf("Hello from a shared library!\n")`, but since the
format string has no conversion specifiers, gcc optimizes the call into
`puts()` at compile time. Either way, the symbol is undefined in
`libmessage.so` itself and is resolved from `libc.so.6`, which is the
`NEEDED` dependency of `libmessage.so`:

```
$ readelf -d libmessage.so | grep NEEDED
 0x0000000000000001 (NEEDED)  Shared library: [libc.so.6]
```

## How will the dynamic loader find `libmessage.so` on another machine?

```
$ readelf -d hello | grep RPATH
 0x000000000000000f (RPATH)  Library rpath: [$ORIGIN]
```

`hello` was linked with `-Wl,-rpath,'$ORIGIN'` (see `LDFLAGS` in the
Makefile). `$ORIGIN` is a literal token understood by the dynamic linker
at *runtime* — it expands to "the directory containing this executable",
wherever that directory happens to be on whatever machine it's copied to.
It is **not** expanded at link time: copying `hello` to a different path,
even on a different host, leaves the ELF's RPATH entry as the literal
string `$ORIGIN` (verified by copying both files to `/tmp/.../elsewhere`
and re-running `readelf -d` on the copy — the entry is unchanged).

So after copying `hello` and `libmessage.so` into the same directory on
another machine, `ld.so` resolves `libmessage.so`'s location relative to
wherever `hello` itself was placed — no absolute host path is baked in.

### Why `$ORIGIN`-rpath over `LD_LIBRARY_PATH`

Both are valid for this exercise. `$ORIGIN` was chosen because:

- It's a property of the binary itself — it works correctly with zero
  extra setup on the target, whereas `LD_LIBRARY_PATH` requires the
  *caller's environment* to be configured correctly every time, which is
  easy to forget (and easy to get wrong for other programs that also read
  that variable).
- It keeps the "the lib lives next to its executable" relationship
  self-describing and portable — correct for any directory the pair is
  copied to, not just one the user remembers to export beforehand.
- It matches how the Makefile already builds the executable
  (`-Wl,-rpath,'$ORIGIN'` in `LDFLAGS`), so no extra wrapper script or
  documentation step is required for a user to run `./hello` after
  copying the two files.

`LD_LIBRARY_PATH` remains documented here as the alternative: running
```
LD_LIBRARY_PATH=. ./hello
```
from the directory containing both files works equally well if `$ORIGIN`
were not set.
