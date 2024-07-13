The CoreLib is a minimal collection of wrapper functions and helpers over the [Native Server API]() aimed at providing a documented API layer that is easy to use and resistant to changes in the implementation details of the Server API.

It uses LibStub to handle embedding and versioning without polluting the global namespace, and CallbackHandler to provide standardized events/callbacks.
