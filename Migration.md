The `nonblocking_ws` branch introduces some breaking changes.

The good news is that `httpz.Request` and `httpz.Response` are largely unchanged. There was some minor changes to the internal `Conn` structure, accessible via `res.conn`, but I doubt if anyone was using this.

There are 3 major area of change.

# 1 - httpz.Server

There used to be 3 variations of `httpz.Server`:
* `httpz.Server()` would map to `httpz.ServerCtx(void, void);