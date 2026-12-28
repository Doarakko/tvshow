# tvshow

![crates](https://img.shields.io/crates/v/tvshow.svg) ![Licence](https://img.shields.io/github/license/Doarakko/tvshow)

Display Japanese TV schedules in the terminal.

## Install

### Cargo

```bash
cargo install tvshow
```

### Homebrew

```bash
brew install Doarakko/tap/tvshow
```

## Usage

```bash
tvshow -h
```

```
tvshow 0.1.3

USAGE:
    tvshow [OPTIONS] [SUBCOMMAND]

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -a, --area <area>       [default: 東京]
    -t, --hours <hours>     [default: 12]

SUBCOMMANDS:
    area    List the names accepted by --area
    help    Prints this message or the help of the given subcommand(s)
```

## Example

List the supported area names without fetching a schedule.

```bash
tvshow area
```

Use one of these names with `--area` or `-a`.

```bash
tvshow -a 福岡 -t 10
```

![sample](./sample.png)

## Credit

This TV schedule is got from [テレビ番組表 G ガイド](https://bangumi.org).

## Contributing

Before submitting a PR, run the CI checks locally:

```bash
# Build
cargo build --release

# Test
cargo test

# Format
cargo fmt

# Lint
cargo clippy --all-targets -- -D warnings
```

## Release

1. Update version in `Cargo.toml`
1. Merge to `main` branch
1. Push git tag
    ```bash
    git tag v0.1.3
    git push origin v0.1.3
    ```
1. Update Homebrew formula
    ```bash
    ./scripts/update-homebrew.sh 0.1.3
    ```

## Licence

MIT
