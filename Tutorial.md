Summary for the impatient
-------------------------

1. Read about [context][] and praise it.
2. See examples ([CLI](https://godoc.org/github.com/cybozu-go/cmd#example-package--Basic), [HTTP server](https://godoc.org/github.com/cybozu-go/cmd#example-package--Http)) and copy them.
3. Wrap [`*http.Server`](https://golang.org/pkg/net/http/#Server) in [`cmd.HTTPServer`](https://godoc.org/github.com/cybozu-go/cmd#HTTPServer).
4. Wrap [`*http.Client`](https://golang.org/pkg/net/http/#Client) in [`cmd.HTTPClient`](https://godoc.org/github.com/cybozu-go/cmd#HTTPClient).  
    Use [`Do`](https://godoc.org/github.com/cybozu-go/cmd#HTTPClient.Do).  Never use `Get`,`Head`,`Post`,`PostForm`.
5. Use [`cmd.CommandContext`](https://godoc.org/github.com/cybozu-go/cmd#CommandContext) instead of [`exec.Command`](https://golang.org/pkg/os/exec/#Command) and [`exec.CommandContext`](https://golang.org/pkg/os/exec/#CommandContext).
6. Do not miss the context.  For HTTP requests, [*http.Request.Context](https://golang.org/pkg/net/http/#Request.Context) gives you one.  
    If uncertain, use [`cmd.Go`](https://godoc.org/github.com/cybozu-go/cmd#Go) to start a goroutine and receive a context for it.
7. Use [`cmd.FieldsFromContext`](https://godoc.org/github.com/cybozu-go/cmd#FieldsFromContext) to prepare log fields.  
    Doing so will add request tracking information to your logs.

The rest of this document is structured as follows:

* [Overview](#overview)
* [Logging](#logging)
* [Context and `Environment`](#environment)
* [HTTP server](#httpserver)
* [HTTP client](#httpclient)
* [Generic server](#server)
* [Command execution](#exec)
* [Tracking activities](#tracking)
* [Further reading](#further)

<a name="overview"></a>
Overview
--------

`github.com/cybozu-go/cmd` is a context-based framework to build well-managed programs.

Our definition of *well-managed* is:
- Important activities are logged.
- Goroutines can be stopped gracefully.

Let's see how we can do this.

<a name="logging"></a>
Logging
-------

We use [`github.com/cybozu-go/log`](https://github.com/cybozu-go/log) for  structured logging.
Among other features, `cybozu-go/log` can be configured to output logs in
[JSON Lines](http://jsonlines.org/) format.

The only thing you must do is to call `LogConfig.Apply`.

A minimal example looks like:
```go
import (
    "github.com/cybozu-go/cmd"
    "github.com/cybozu-go/log"
)

func main() {
    flag.Parse()
    cmd.LogConfig{}.Apply()
    log.Info("test", map[string]interface{}{
        "field1": 123,
        "field2": ["a", "b", "c"],
    })
}
```

More concrete example is [here](https://godoc.org/github.com/cybozu-go/cmd#example-LogConfig).

<a name="environment"></a>
Context and `Environment`
-------------------------

[`context`](https://golang.org/pkg/context/) is a new package introduced in Go 1.7.
Problems that `context` solves well include:

- Stop a goroutine on a signal or a deadline whichever comes first.
- Cancel goroutines immediately when one of them returns an error.
- Carry request-scoped values between function calls.

[`Environment`](https://godoc.org/github.com/cybozu-go/cmd#Environment) is built on top of
`context` to provide a kind of barrier synchronization of goroutines.  A notable difference
from barriers is that `Environment` owns a base context which is inherited by goroutines
started by its [`Go`](https://godoc.org/github.com/cybozu-go/cmd#Environment.Go) method.

```go
import (
    "github.com/cybozu-go/cmd"
    "github.com/cybozu-go/log"
)

func main() {
    env := cmd.NewEnvironment(context.Background())

    // If a goroutine started by Go returns non-nil error,
    // the framework calls env.Cancel(err) to signal other
    // goroutines to stop soon.
    env.Go(func(ctx context.Context) error {
        // do something
    })
    env.Go(...)

    // Stop declares no more Go is called.
    // This is optional if env.Cancel will be called
    // at some point (or by a signal).
    env.Stop()

    // Wait returns when all goroutines return.
    err := env.Wait()

    // err is an error passed to env.Cancel, or nil
    // if no one called Cancel.
    if err != nil {
        log.ErrorExit(err)
    }
}
```

Calling [`Cancel`](https://godoc.org/github.com/cybozu-go/cmd#Environment.Cancel) for an
environment cancels the base context and will effectively signals all goroutines started
by its `Go` to return quickly.  If one of the goroutines started by `Go` returns a non-nil
error, the framework calls `Cancel` immediately.

### The global environment

The framework initializes an `Environment` as the global environment.  The global environment
can be referenced from everywhere via package-level functions such as
[`Go`](https://godoc.org/github.com/cybozu-go/cmd#Go), and
[`Cancel`](https://godoc.org/github.com/cybozu-go/cmd#Cancel).

The framework also installs a signal handler that calls `Cancel` for the global environment
when the program receives SIGINT or SIGTERM.

We think depending on the global environment is advisable, but you can go without it anyway.

<a name="httpserver"></a>
HTTP server
-----------

[`HTTPServer`](https://godoc.org/github.com/cybozu-go/cmd#HTTPServer) is a wrapper for
[`*http.Server`](https://golang.org/pkg/net/http/#Server).  It provides access logs and
graceful stop function.

Unlike `*http.Server`, `HTTPServer`'s [`ListenAndServe`](https://godoc.org/github.com/cybozu-go/cmd#HTTPServer.ListenAndServe)
returns immediately.  The server itself runs in a goroutine started by `Go` in an environment.

Example of its usage is [here](https://github.com/cybozu-go/cmd/blob/master/example_test.go#L41).

<a name="httpclient"></a>
HTTP client
-----------

[`HTTPClient`](https://godoc.org/github.com/cybozu-go/cmd#HTTPClient) is a wrapper for
[`*http.Client`](https://golang.org/pkg/net/http/#Client).  It records HTTP request logs
by overriding [`Do`](https://godoc.org/github.com/cybozu-go/cmd#HTTPClient.Do).

Go 1.7 adds context to `*http.Request` to support context-based cancellation.  Users of
this framework should set a context to it by [`http.Request.WithContext`](https://golang.org/pkg/net/http/#Request.WithContext),
then pass it to `Do`.  For this reason, the framework prohibits use of `Get`, `Head`,
`Post`, and `PostForm` methods.  If called, they cause panic.

Example:
```go
import (
    "flag"
    "http"

    "github.com/cybozu-go/cmd"
    "github.com/cybozu-go/log"
)

func main() {
    flag.Parse()
    cmd.LogConfig{}.Apply()

    client := &cmd.HTTPClient{
        Client: &http.Client{},
        Severity: log.LvDebug,    // record successful requests as debug level logs.
    }

    cmd.Go(func(ctx context.Context() error) {
        req, _ := http.NewRequest("GET", "http://...", nil)
        req = req.WithContext(ctx)
        resp, err := client.Do(req)
        if err != nil {
            return err
        }
        // use resp
        return nil
    })

    cmd.Stop()
    err := cmd.Wait()
    if err != nil {
        log.ErrorExit(err)
    }
}
```

<a name="server"></a>
Generic server
--------------

[`Server`](https://godoc.org/github.com/cybozu-go/cmd#Server) provides a skeleton
implementation of generic network servers.  It provides graceful stop function.

A minimal example can be found [here](https://github.com/cybozu-go/cmd/blob/master/server_test.go#L32-L46).

<a name="exec"></a>
Command execution
-----------------

[`LogCmd`](https://godoc.org/github.com/cybozu-go/cmd#LogCmd) is a wrapper for
[`*exec.Cmd`](https://golang.org/pkg/os/exec/#Cmd).  It records command execution logs
by overriding `*exec.Cmd` methods such as `Run`, `Output`, and `Wait`.

Use [`CommandContext`](https://godoc.org/github.com/cybozu-go/cmd#CommandContext) to
initialize `LogCmd` struct.

<a name="tracking"></a>
Tracking activities
-------------------

This is the final part of this tutorial.  Please read the background story first.

### Backgrounds

Modern web backend typically consists of many services.  A request to an application
often involves several other requests to internal services.  We want to track such
requests between servers.

Further, Go does not provide a way to identify goroutines.  There is no goroutine ID.
In order to track activities of a goroutine, we need to pass some ID between functions
and/or methods.

### Using context for ID propagation

Fortunately, we already have a good method to convey such tracking information.
Yes `context` is it.

The framework propagates such ID, called *request ID*, as a context value between
function/method calls and imports/exports request ID via HTTP header.

The context key for request ID is [`RequestIDContextKey`](https://godoc.org/github.com/cybozu-go/cmd#pkg-constants).
[`WithRequestID`](https://godoc.org/github.com/cybozu-go/cmd#WithRequestID) is a function to embed a new request ID
in a context.

### ID auto generation

`HTTPServer` issues a new request ID if an incoming request does not have
"X-Cybozu-Request-ID" header.  Note that the context of an HTTP request
can be referenced by [`http.Request.Context`](https://golang.org/pkg/net/http/#Request.Context).

`Server` issues a new request ID for each new connection.

`Environment.Go` issues a new request ID for each goroutine.

### Logging

`HTTPServer`, `HTTPClient`, `LogCmd` record their activities into logs.
The logs have request ID field if contexts given to them have request IDs.

You need to set a context in `http.Request` before calling `HTTPClient.Do` as follows:
```go
// Initialize at some point.
var client *cmd.HTTPClient

func foo(ctx context.Context) error {
    r, err := http.NewRequest("GET", "http://.../", nil)
    if err != nil {
        return err
    }

    // Set context.
    // You can also specify request timeout by:
    // ctx, cancel := context.WithCancel(ctx, timeout)
    r = r.WithContext(ctx)

    resp, err := client.Do(r)
    if err != nil {
        return err
    }
    defer resp.Body.Close()

    // use resp
}
```

Use [`FieldsWithContext`](https://godoc.org/github.com/cybozu-go/cmd#FieldsFromContext)
function to prepare log fields if you want to record logs by yourself:
```go
func foo(ctx context.Context) {
    fields := cmd.FieldsWithContext(ctx)
    fields["other_field"] = "other value"
    log.Info("log message", fields)
}
```

<a name="further"></a>
Further reading
---------------

* [github.com/cybozu-go/log](https://github.com/cybozu-go/log)
* [[Graceful restart]]

[context]: https://blog.golang.org/context