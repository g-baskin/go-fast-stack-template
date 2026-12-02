# Local Go report viewer

Goal: let a reader open a fictional report, see which findings matter first, and read the suggested fixes. This is a standalone prototype, not a Lockpick port. The public guides are not application source; without the original app or production measurements we cannot verify format compatibility, cost savings or UX improvements over Lockpick.

Build in a new standalone directory, `../lockpick-report-viewer/`, not a branch of Go Fast Stack. That path was absent at planning time. Recheck before creating it; stop rather than overwrite existing work. If the workspace cannot write to the sibling directory, request access rather than building inside the template. No Git initialization, installs, scans, uploads, outbound calls, commits, pushes, paid services or deployment.

## Steps

1. Create `go.mod` for a standard-library-only module using the installed Go toolchain. In `report.go` define `Report`, `Finding` and `sampleReport()` with three synthetic findings of different severities, each with a plain-language impact and suggested fix. Use no real targets or customer data.
2. In `main.go`, implement `newHandler(report)` and `main()`. Serve one read-only report at `/` using an embedded `report.html` and `html/template` autoescaping. Label it as sample data, put higher-severity findings first, show severity in text, and give an empty report a clear message. Listen only on `127.0.0.1` on a free port and print the URL. No external assets or user-supplied URLs.
3. In `main_test.go`, exercise the handler with `httptest`: check report labels and content, severity order, empty state, escaping, unknown paths and unsupported methods. In `README.md`, document `go run .`, how to stop it, and the synthetic-only scope.
4. From the standalone directory run `gofmt -l .`, `go vet ./...`, `go test ./...` and `go build ./...` with `GOTOOLCHAIN=local` and `GOPROXY=off`. Review the listener, escaping and absence of outbound requests. Fix medium-or-higher security findings and rerun affected checks, or stop for an explicit owner decision.
5. Perform final quality review after security review: launch the viewer, open its printed loopback URL in a browser, verify the report is readable on desktop and mobile, and confirm that reading findings requires no network requests beyond localhost. Report observed results without claiming production parity or savings.
