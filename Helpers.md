# Helpers
Here's examples of all the helper functions, sorted by module. If you need more specific documentation, look on [docs.rs](https://docs.rs/lab_grader).

You can import any helpers module with
```rust
use lab_grader::[module_name];
```

# `helpers::fs` - File System
Don't get this confused with `std::fs`. It's not the same.

## `file_exists`
Returns true if the file (or directory!) exists. Relative to the file that the compiled executable is being run in. If you're paranoid, use [`std::fs::canonicalize`](https://doc.rust-lang.org/std/fs/fn.canonicalize.html) to get a full path.
```rust
assert!( fs::file_exists("Cargo.toml") );
```

## `file_contains`
Returns true if a file contains the provided string. Case sensitive.

```rust
assert!( fs::file_contains("Cargo.toml", "version") );
```
