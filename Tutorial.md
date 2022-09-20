Summary for the impatient
-------------------------

1. Read about [context][] and praise it.
2. See examples ([CLI](https://godoc.org/github.com/cybozu-go/well#example-package--Basic), [HTTP server](https://godoc.org/github.com/cybozu-go/well#example-package--Http)) and copy them.
3. Wrap [`*http.Server`](https://golang.org/pkg/net/http/#Server) in [`well.HTTPServer`](https://godoc.org/github.com/cybozu-go/well#HTTPServer).
4. Wrap [`*http.Client`](https://golang.org/pkg/net/http/#Client) in [`well.HTTPClient`](https://godoc.org/github.com/cybozu-go/well#HTTPClient).  
    Use [`Do`](https://godoc.org/github.com/cybozu-go/well#HTTPClient.Do).  Never use `Get`,`Head`,`Post`,`PostForm`.
5. Use [`well.CommandContext`](https://godoc.org/github.com/cybozu-go/well#CommandContext) instead of [`exec.Command`](https://golang.org/pkg/os/exec/#Command) and [`exec.CommandContext`](https://golang.org/pkg/os/exec/#CommandContext).
6. Use [`well.FieldsFromContext`](https://godoc.org/github.com/cybozu-go/well#FieldsFromContext) to prepare log fields.  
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

`github.com/cybozu-go/well` is a context-based framework to build well-managed programs.

Our definition of *well-managed* is:
- Important activities are logged.
- Goroutines can be stopped gracefully.
- Signals are handled properly.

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
    "github.com/cybozu-go/log"
    "github.com/cybozu-go/well"
)

func main() {
    flag.Parse()
    well.LogConfig{}.Apply()
    log.Info("test", map[string]interface{}{
        "field1": 123,
        "field2": []string{"a", "b", "c"},
    })
}
```

More concrete example is [here](https://godoc.org/github.com/cybozu-go/well#example-LogConfig).

<a name="environment"></a>
Context and `Environment`
-------------------------

[`context`](https://golang.org/pkg/context/) is a new package introduced in Go 1.7.
Problems that `context` solves well include:

- Stop a goroutine on a signal or a deadline whichever comes first.
- Cancel goroutines immediately when one of them returns an error.
- Carry request-scoped values between function calls.

[`Environment`](https://godoc.org/github.com/cybozu-go/well#Environment) is built on top of
`context` to provide a kind of barrier synchronization of goroutines.  A notable difference
from barriers is that `Environment` owns a base context which is inherited by goroutines
started by its [`Go`](https://godoc.org/github.com/cybozu-go/well#Environment.Go) method.

```go
import (
    "github.com/cybozu-go/log"
    "github.com/cybozu-go/well"
)

func main() {
    env := well.NewEnvironment(context.Background())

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

Calling [`Cancel`](https://godoc.org/github.com/cybozu-go/well#Environment.Cancel) for an
environment cancels the base context and will effectively signals all goroutines started
by its `Go` to return quickly.  If one of the goroutines started by `Go` returns a non-nil
error, the framework calls `Cancel` immediately.

### The global environment

The framework initializes an `Environment` as the global environment.  The global environment
can be referenced from everywhere via package-level functions such as
[`Go`](https://godoc.org/github.com/cybozu-go/well#Go), and
[`Cancel`](https://godoc.org/github.com/cybozu-go/well#Cancel).

The framework also installs a signal handler that calls `Cancel` for the global environment
when the program receives SIGINT or SIGTERM.

You can create a new environment that inherits the global environment like the following code:

```go
import (
	"context"

	"github.com/cybozu-go/well"
)

func main() {
	well.Go(func(ctx context.Context) error {
		env := well.NewEnvironment(ctx)
		env.Go(func(ctx context.Context) error {
			// do something
		})

		env.Stop()
		env.Wait()
		return nil
	})

	well.Stop()
	well.Wait()
}
```

You can also pass an arbitrary context to `NewEnvironment` if you do not need the global context like so: `well.NewEnvironment(context.Background())`.
Note that by doing so you lose the benefits offered by the global environment like signal handling.

<a name="httpserver"></a>
HTTP server
-----------

[`HTTPServer`](https://godoc.org/github.com/cybozu-go/well#HTTPServer) is a wrapper for
[`*http.Server`](https://golang.org/pkg/net/http/#Server).  It provides access logs and
graceful stop function.

Unlike `*http.Server`, `HTTPServer`'s [`ListenAndServe`](https://godoc.org/github.com/cybozu-go/well#HTTPServer.ListenAndServe)
returns immediately.  The server itself runs in a goroutine started by `Go` in an environment.

Example of its usage is [here](https://github.com/cybozu-go/well/blob/48f6c7bdb67b8884a6ac79d0395138a25ee49cef/example_test.go#L55).

<a name="httpclient"></a>
HTTP client
-----------

[`HTTPClient`](https://godoc.org/github.com/cybozu-go/well#HTTPClient) is a wrapper for
[`*http.Client`](https://golang.org/pkg/net/http/#Client).  It records HTTP request logs
by overriding [`Do`](https://godoc.org/github.com/cybozu-go/well#HTTPClient.Do).

Go 1.7 adds context to `*http.Request` to support context-based cancellation.  Users of
this framework should set a context to it by [`http.Request.WithContext`](https://golang.org/pkg/net/http/#Request.WithContext),
then pass it to `Do`.  For this reason, the framework prohibits use of `Get`, `Head`,
`Post`, and `PostForm` methods.  If called, they cause panic.

Example:
```go
import (
    "flag"
    "http"

    "github.com/cybozu-go/log"
    "github.com/cybozu-go/well"
)

func main() {
    flag.Parse()
    well.LogConfig{}.Apply()

    client := &well.HTTPClient{
        Client: &http.Client{},
        Severity: log.LvDebug,    // record successful requests as debug level logs.
    }

    well.Go(func(ctx context.Context() error) {
        req, _ := http.NewRequest("GET", "http://...", nil)
        req = req.WithContext(ctx)
        resp, err := client.Do(req)
        if err != nil {
            return err
        }
        // use resp
        return nil
    })

    well.Stop()
    err := well.Wait()
    if err != nil {
        log.ErrorExit(err)
    }
}
```

<a name="server"></a>
Generic server
--------------

[`Server`](https://godoc.org/github.com/cybozu-go/well#Server) provides a skeleton
implementation of generic network servers.  It provides graceful stop function.

A minimal example can be found [here](https://github.com/cybozu-go/well/blob/5a2c7f22139988fd2048572bb23368f9fafcf984/server_test.go#L50-L55).

<a name="exec"></a>
Command execution
-----------------

[`LogCmd`](https://godoc.org/github.com/cybozu-go/well#LogCmd) is a wrapper for
[`*exec.Cmd`](https://golang.org/pkg/os/exec/#Cmd).  It records command execution logs
by overriding `*exec.Cmd` methods such as `Run`, `Output`, and `Wait`.

Use [`CommandContext`](https://godoc.org/github.com/cybozu-go/well#CommandContext) to
initialize `LogCmd` struct.

<a name="tracking"></a>
Tracking activities
-------------------

This part of tutorial is fairly long and therefore separated in [[Activity tracking]].

<a name="further"></a>
Further reading
---------------

* [github.com/cybozu-go/log](https://github.com/cybozu-go/log)
* [[Graceful restart]]

[context]: https://blog.golang.org/context