## Compile-time interface check in Go

```go
var _ port.Storage = (*PostgresRepository)(nil)
```

This line does nothing at runtime. It exists so the compiler fails the build if `PostgresRepository` does not implement `port.Storage`.

### What it does

Go checks interface satisfaction only when a value is assigned to an interface type. This statement is that assignment, written so it never runs:

1. `(*PostgresRepository)(nil)` is a typed nil: a `*PostgresRepository` whose value is `nil`. The type is what matters. The compiler looks at the pointer type's method set, not at a live object.
2. That value is assigned to a variable of type `port.Storage`. Assignment to an interface type is legal only if the concrete type implements every method of the interface, with matching signatures.
3. `_` discards the value. Nothing is stored, nothing is called, and the nil pointer is never dereferenced.

If a method is missing, renamed, or has the wrong signature, `go build` fails at this line. For example:

```text
cannot use (*PostgresRepository)(nil) (value of type *PostgresRepository) as port.Storage value in variable declaration:
    *PostgresRepository does not implement port.Storage (missing method Save)
```

### Why it is written this way

Interfaces in Go are implicit. A type implements an interface by having the methods. There is no `implements` keyword, so nothing forces the check unless some code actually uses the type as that interface.

Wiring in `main` often does that check eventually, but only for the concrete constructor you happen to pass. A repository that is not yet plugged in, or a method that drifts after a port change, can compile until a caller exercises it. The blank assignment makes the contract local and immediate: the adapter file itself asserts "this type is a `port.Storage`."

The pointer form matches how the type is used. Methods with pointer receivers live on `*PostgresRepository`, not on `PostgresRepository`. Checking the value type would fail even when the pointer type is the real implementation. `nil` avoids constructing a repository (no database, no config) just to satisfy the type checker.

### Where it applies

This belongs in the adapter, next to the implementation, one line per port:

```go
var _ port.Storage = (*PostgresRepository)(nil)
```

It is the compile-time seam in a hexagonal layout: `port` defines the interface, the adapter claims to implement it, and the compiler enforces the claim. Change the port and every adapter with this line breaks until it catches up. This service uses the same pattern for the GPS repository:

```12:12:internal/adapter/postgres/gps_fix_repository.go
var _ port.GPSFixRepository = (*GPSFixRepository)(nil)
```
