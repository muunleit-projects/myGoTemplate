# myGoTemplate

Minimal template for new Go modules, following the official
[module layout guide](https://go.dev/doc/modules/layout).

## Usage

Create a new project from this template with
[`gonew`](https://pkg.go.dev/golang.org/x/tools/cmd/gonew), which copies it
and rewrites the module path:

```sh
go install golang.org/x/tools/cmd/gonew@latest
gonew github.com/muunleit-projects/myGoTemplate github.com/muunleit-projects/<new-project>
```

Afterwards:

- update year and name in `LICENSE`
- replace this README

## Development

```sh
go test ./...   # run tests
go vet ./...    # static checks
go run .        # run the program
```

CI (`.github/workflows/ci.yml`) runs `go vet`, `go test -race` and
`golangci-lint` on every push to `main` and on pull requests.

## Growing the layout

Start flat. Add structure only when needed:

- `internal/<pkg>/` – packages that other modules must not import
- `cmd/<name>/main.go` – once the repo builds more than one binary
