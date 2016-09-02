This page describes how to track important activities between servers and
between function/method calls.

* [Backgrounds](#backgrounds)
* [How to propagate request ID](#propagation)
* [ID generation](#id-generation)
* [Logging](#logging)

Backgrounds
-----------

Modern web backends typically consist of many services.  A request to an application
often involves several other requests to internal services.  We want to track such
requests between servers.

Further, Go does not provide a way to identify goroutines.  There is no goroutine ID.
In order to track activities of a goroutine, we need to pass some ID between functions
and/or methods.

<a name="propagation"></a>
How to propagate request ID
---------------------------

Fortunately, we already have a good method to convey such tracking information.
Yes `context` is it.

The framework propagates such ID, called *request ID*, as a context value between
function/method calls and imports/exports request ID via HTTP header.

The context key for request ID is [`RequestIDContextKey`](https://godoc.org/github.com/cybozu-go/cmd#pkg-constants).
[`WithRequestID`](https://godoc.org/github.com/cybozu-go/cmd#WithRequestID) is a function to embed a new request ID
in a context.

ID generation
-------------

`HTTPServer` issues a new request ID if an incoming request does not have
"X-Cybozu-Request-ID" header.  Note that the context of an HTTP request
can be referenced by [`http.Request.Context`](https://golang.org/pkg/net/http/#Request.Context).

`Server` issues a new request ID for each new connection.

`Environment.GoWithID` issues/overwrites a new request ID for each goroutine.

Logging
-------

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