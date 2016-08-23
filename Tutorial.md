Quick start
-----------

1. Read about [context][] and praise it.
2. See examples ([1](https://godoc.org/github.com/cybozu-go/cmd#example-package--Basic), [2](https://godoc.org/github.com/cybozu-go/cmd#example-package--Http)) and copy them.
3. Wrap [`*http.Server`](https://golang.org/pkg/net/http/#Server) in [`cmd.HTTPServer`](https://godoc.org/github.com/cybozu-go/cmd#HTTPServer).
4. Wrap [`*http.Client`](https://golang.org/pkg/net/http/#Client) in [`cmd.HTTPClient`](https://godoc.org/github.com/cybozu-go/cmd#HTTPClient).  
    Use [`Do`](https://godoc.org/github.com/cybozu-go/cmd#HTTPClient.Do).  Never use `Get`,`Head`,`Post`,`PostForm`.
5. Use [`cmd.CommandContext`](https://godoc.org/github.com/cybozu-go/cmd#CommandContext) instead of [`exec.Command`](https://golang.org/pkg/os/exec/#Command) and [`exec.CommandContext`](https://golang.org/pkg/os/exec/#CommandContext).
6. Do not miss the context.  For HTTP requests, [*http.Request.Context](https://golang.org/pkg/net/http/#Request.Context) gives you one.  
    You can pick the base context from the ground by [`cmd.Context`](https://godoc.org/github.com/cybozu-go/cmd#Context) to begin with.

The rest of this document is structured as follows:

* [Overview](#overview)
* [Context and `Environment`](#environment)
* [HTTP server](#httpserver)
* [HTTP client](#httpclient)
* [Generic server](#server)
* [Logging and tracking](#logging)

<a name="overview"></a>
Overview
--------

`github.com/cybozu-go/cmd` is a context-based framework to build well-managed programs.

By *managed*, we mean:
- Goroutines can be stopped gracefully.
- Important activities are logged.

Let's see how we can do this:

<a name="environment"></a>
Context and `Environment`
-------------------------

[`context`](https://golang.org/pkg/context/) is a new package introduced in Go 1.7.
Example problems that `context` solves well include:

- Stop a goroutine on whichever comes first, a signal or deadline.
- Cancel goroutines immediately when one of them returns an error.
- Carry request-scoped values between function calls.

[`Environment`](https://godoc.org/github.com/cybozu-go/cmd#Environment) is built on top of
`context` to provide a kind of barrier synchronization of goroutines.  A notable difference
from barriers is that `Environment` owns a base context which is inherited by goroutines
started by its [`Go`](https://godoc.org/github.com/cybozu-go/cmd#Environment.Go) method.

Calling [`Cancel`](https://godoc.org/github.com/cybozu-go/cmd#Environment.Cancel) for an
environment cancels the base context and will effectively signals all goroutines started
by its `Go` to return quickly.  If one of the goroutines started by `Go` returns a non-nil
error, the framework calls `Cancel` immediately.

### The global environment

The framework initializes an `Environment` as the global environment.  The global environment
can be referenced from everywhere via package-level functions such as [`Context`](https://godoc.org/github.com/cybozu-go/cmd#Context),
[`Go`](https://godoc.org/github.com/cybozu-go/cmd#Go), and [`Cancel`](https://godoc.org/github.com/cybozu-go/cmd#Cancel).

The framework also installs a signal handler that calls `Cancel` for the global environment
when the program receives SIGINT or SIGTERM.

Although we recommend that you depend on the global environment, you can safely ignore it.

<a name="httpserver"></a>
HTTP server
-----------

<a name="httpclient"></a>
HTTP client
-----------

<a name="server"></a>
Generic server
--------------

<a name="logging"></a>
Logging and tracking
--------------------

[context]: https://blog.golang.org/context