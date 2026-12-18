# cxxmodules

A Go library for checking C++ named modules in a configured build. It uses
only the Go standard library. Install it with `go get github.com/zhscn/cxxmodules`.

A source file tells you which modules it imports. The build system determines
which providers are available for a given configuration and which ones a
consumer may import by name. Supply the selected files and dependency edges
for one configuration at a time.

1. Parse each source with `Parse` or `ParseFile`. Set `File.Visibility` to
   `PUBLIC` or `PRIVATE` when the build system enforces visibility.
2. Call `Check` for each target to detect duplicate providers and check
   partition imports and re-exports.
3. Build a `map[string]Target` keyed by stable target IDs. Put private
   dependencies in `Direct` and dependencies exposed to consumers in
   `Forward`. Include ordinary translation units in `Files` so their
   imports are checked too. Call `CheckGraph` for each target ID.

Set `Incomplete` when dependencies or generated providers are missing.
`ReviewVisibility` skips incomplete graphs because an unobserved consumer
may still need a public module. Treat findings with a `review-` prefix as
suggestions. Headers, linking and external consumers can require dependencies
that have no corresponding named import.

The parser reads source text without running a preprocessor. Use the compiler
to validate imports affected by macros or conditional compilation.
