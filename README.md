# bloodpass

A secure password and passphrase generator. Written in [Blood](https://blood-lang.org/), the pre-alpha
systems language from Anomaly (the OpenCode team). Built on 2026-12-30
against **Blood 0.0.28**. Blood is early pre-alpha with no backward
compatibility, so expect this code to need changes as the language moves.

## Usage

```
bloodpass [OPTIONS]
  -l N, --length N   password length (default 20)
  -n N, --count N    how many to generate (default 1)
      --no-symbols   exclude symbols from the default pool
      --lower/--upper/--digits/--symbols
                     select exactly the named character classes
                     (default: all classes)
  -p, --passphrase   passphrase mode (205-word built-in list)
      --words N      words per passphrase (default 5)
      --sep S        passphrase separator (default -)
  -q, --quiet        do not print the entropy line (stderr)
  -h, --help         this help
  -V, --version      version
```

```sh
bloodpass                 # 20 chars, ~129 bits
bloodpass -l 32 -n 5
bloodpass --digits --lower -l 16
bloodpass -p --words 6    # ~46 bits
```

All randomness comes from the OS CSPRNG through Blood's
`std.sys.Random` effect — never a seeded PRNG — and character/word
selection uses rejection sampling, so there is no modulo bias. At
least one character from each selected class is guaranteed (when the
length allows), then Fisher-Yates shuffled. Passwords go to stdout;
the entropy estimate goes to stderr so stdout stays pipeable. The
estimate is `length * log2(pool)`; the class guarantee lowers the
true value slightly, and the tool says so.

Honest limits: the 205-word passphrase list is small next to
diceware's 7,776 words (~7.7 bits/word vs ~12.9), so use more words
for the same strength. No pronounceable mode, no clipboard support.

## Build

```sh
# install Blood first: https://blood-lang.org/
blood test
blood build   # produces ./bloodpass (169 KB on Linux x86-64)
```

## License

MIT
