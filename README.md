# rust-directory-tree

Print a sorted, readable directory tree.

```sh
cargo run -- .
cargo run -- ./src --depth 2
cargo run -- ./workspace --dirs-only
cargo test
```

Options: `--depth N` limits displayed directory nesting; `--dirs-only` displays directories and omits files. The tool does not follow symlinks or modify the filesystem.

## License

MIT.
