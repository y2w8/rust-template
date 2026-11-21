# {{project-name}}

{{description}}

## Development

Common tasks are automated via [`just`](https://github.com/casey/just):

```sh
just --list          # List all available recipes
just run             # Run locally
just ci              # Run rustfmt, clippy, and tests
just release patch   # Bump version, update CHANGELOG.md via git-cliff, tag & push
```

## License

Licensed under the [{{license}}](LICENSE) license.
