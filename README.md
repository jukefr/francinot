# francinot

Minimal Bash test runner for 42 school C projects that runs multiple community test suites through one command without heavy wrappers.

![42](https://img.shields.io/badge/42-Test%20Runner-000000?style=flat-square&logo=42&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)](https://github.com/jukefr/francinot/blob/main/LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/cmoswipe)

## Supported modules

- `libft`: runs `libft-war-machine`, `libftTester`, `libft-unit-test`, `juke_libft_tests`, and `francinette`
- `ft_printf`: runs `printfTester` and `juke_ft_printf_tests`

Read the scripts inside [`libft/`](./libft) and [`ft_printf/`](./ft_printf) before running them so you know what each tester executes.

## Installation

```bash
git clone https://github.com/jukefr/francinot.git
```

Add `francinot` to your `PATH` or create an alias in `.bashrc` / `.zshrc`.

## Usage

Run from your 42 project directory:

```bash
francinot <module> <m|b>

francinot libft m       # mandatory tests
francinot libft b       # bonus tests
francinot ft_printf m
```

## Adding a tester

Drop an executable Bash script inside `<module>/` that accepts `$1` (`m` or `b`). `francinot` executes every file in the matching module folder.

## License

GPL-3.0-or-later. See [LICENSE](./LICENSE).
