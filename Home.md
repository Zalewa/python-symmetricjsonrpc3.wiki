Welcome to the python-symmetricjsonrpc3 wiki!

# TODO

- [ ] RPCClient and RPCServer should enable a non-monkey-patched Reader and Writer substitution so that custom protocols can be defined.
- [ ] A dispatch thread pool for RPCClient.
- [ ] An RPC dispatcher decoupled from RPCClient or multi-threading, with unit test and complete protocol error handling.
- [ ] A way to register objects and functions as Request handlers.
- [ ] JSON-RPC 2.0 batch requests.
- [ ] JSON-RPC 2.0 malformed requests handling.
- [ ] Restore some support for JSON-RPC 1, as the protocol can be backwards-compatible.
- [ ] Ensure it works on the MS Windows platform.