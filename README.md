# amalgame-logging

Pure-Amalgame logging facade for [Amalgame](https://github.com/amalgame-lang/Amalgame).
Four levels (**Debug** / **Info** / **Warn** / **Error**) emitted to
stderr with a UTC ISO 8601 timestamp + fixed-width label, plus an
optional file sink.

Originally bundled in amc's `src/stdlib/logging.am`; extracted into
this external package as part of the framework split (post-v0.7.5).

## Install

```bash
amc package add logging                  # via the curated index
amc package add github.com/amalgame-lang/amalgame-logging@v0.3.0
```

Requires **amc 0.7.7+** for the facade pre-compile + cross-class
forward decl fix.

## Surface

```amalgame
import Amalgame.Logging

class Program {
    public static void Main() {
        Log.SetMinLevel("info")        // "debug" | "info" | "warn" | "error"
        Log.SetFile("/tmp/app.log")    // optional file sink (append)

        Log.Debug("won't print at info level")
        Log.Info("starting")
        Log.Warn("watch out")
        Log.Error("boom")

        Log.SetFile("")                // unset the file sink
    }
}
```

Each line is formatted as `<ISO8601-UTC> LEVEL message` and goes
to **stderr** (plus the file sink if set). Level names are
case-insensitive on the first letter — `"DEBUG"`, `"debug"`,
`"Debug"` all map to the same code.

## JSON lines (v0.3.0)

For log collectors (Loki, Elasticsearch, Cloud Logging, Datadog…),
switch to one JSON object per line:

```amalgame
Log.SetFormat("json")              // "text" (default) | "json"
Log.SetField("service", "orders")  // added to every line
Log.SetField("env", "prod")

Log.Info("started")
// {"ts":"2026-12-21T10:00:00Z","level":"info","msg":"started","service":"orders","env":"prod"}

let f = new Map<string, string>()
f.Set("user", userId)
f.Set("status", "401")
Log.Event("warn", "login refused", f)
// {"ts":"…","level":"warn","msg":"login refused","service":"orders","env":"prod","user":"u42","status":"401"}
```

| Function | Notes |
|---|---|
| `Log.SetFormat(name)` / `Log.GetFormat()` | `"json"` or `"text"`; anything else selects text |
| `Log.SetField(key, value)` | Added to every JSON line; ignored in text format |
| `Log.ClearFields()` | Removes the fields set with `SetField` |
| `Log.Event(level, msg, fields)` | One event with its own `Map<string, string>` fields; in text format they are appended as ` key=value` |
| `Log.Raw(line)` | Writes `line` as is (v0.2.0) |

Strings are JSON-escaped (quotes, backslashes, control characters);
UTF-8 passes through unchanged. Timestamps are UTC, second
resolution. Values are strings: convert numbers with
`String.FromInt` before passing them.

## Tests

```bash
./tests/run_tests.sh /path/to/amc
```

## License

Apache-2.0 — see `LICENSE`. No vendored third-party code.
