# Go standards

The project's Go version (in `go.mod`) and tools win. `gofmt` and `go vet ./...` must pass.

## Code
- Handle every error once: return it with context, `fmt.Errorf("read config: %w", err)`, or log it, not both. Compare with `errors.Is` and `errors.As`, never by text.
- `panic` is only for bugs that cannot happen, not for bad input or failed calls.
- `context.Context` is the first parameter of anything that waits, and is passed on. Do not store it in a struct or replace it with `context.Background()` halfway.
- `defer` the close right after a successful open. For files you write, check the error from `Close`.
- Small interfaces, defined where they are used. Accept interfaces, return concrete types. No interface with one implementation unless a test or a caller needs it.
- No package-level mutable state and no work in `init`. Pass dependencies in.
- Large input is read as a stream, with a limit.

## Concurrency
- Every goroutine has a known way to end, and someone who waits for it and gets its error.
- The sender closes a channel. Bound the number of workers. Protect shared data with a mutex or give it one owner.

## Command line tools
- `main` only parses flags, calls a function that returns an error, prints it and exits. `os.Exit` and `log.Fatal` appear nowhere else, because they skip `defer`.
- Results go to stdout, messages to stderr, and failure exits with a non-zero code.

## Security
- `exec.CommandContext(ctx, name, args...)`. Never `sh -c` with input in it. An argument from input must not be read as a flag.
- `http.DefaultClient` and `http.ListenAndServe` have no timeouts: create a client or server with them. Close response bodies, and limit them with `io.LimitReader` or `http.MaxBytesReader`.
- File names from input are opened through `os.Root` (Go 1.24 or later), so they cannot leave the folder.
- `crypto/rand`, not `math/rand`, for tokens. `html/template`, not `text/template`, for HTML. SQL goes through parameters. No `InsecureSkipVerify`, unless the spec asks for it for a given target.

## Tests
- Standard `testing`, with table tests and `t.Run`. `t.TempDir` for files, `t.Setenv` for the environment, `httptest` for HTTP.
- Run `go test -race ./...` when the code has goroutines. Do not wait with `time.Sleep`: wait for the event itself.
