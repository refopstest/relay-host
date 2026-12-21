# relay-host (test)

Public host for the runner relay (design and Worker: azdevex/runner-relay). The workflow is dispatched only by the relay Worker; it holds **no secrets**: it proves itself to the Worker with its GitHub OIDC token, receives a just-in-time runner config, and runs one private job. Logs carry only an opaque id.
