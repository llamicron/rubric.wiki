Here's examples of all the helper functions, sorted by module. If you need more specific documentation, look on [docs.rs](https://docs.rs/lab_grader).

## Importing
You can import all the helper modules like this
```rust
use lab_grader::*;
```

Or import any specific helper module with
```rust
use lab_grader::[module_name];
```


***







# File System - `helpers::fs`
File system operations. Don't get this confused with `std::fs`. It's not the same.

### `file_exists`
Returns true if the file (or directory!) exists. Relative to the file that the compiled executable is being run in. If you're paranoid, use [`std::fs::canonicalize`](https://doc.rust-lang.org/std/fs/fn.canonicalize.html) to get a full path.
```rust
assert!( fs::file_exists("Cargo.toml") );
```

### `file_contains`
Returns true if a file contains the provided string. Case sensitive.

```rust
assert!( fs::file_contains("Cargo.toml", "version") );
```

***


# Web - `helpers::web`
These functions relate to making web requests. They use the [`reqwest`](https://docs.rs/reqwest/0.10.4/reqwest/) crate.

All of these functions use the `blocking` feature of reqwest, meaning they'll block until the request returns. You can make asynchronous requests with the reqwests crate, but that would involve more complicated code. I'm trying to keep it simple.

### `get`
Makes a GET request to the given URL, returning a [`Result<Response>`](https://docs.rs/reqwest/0.10.4/reqwest/blocking/struct.Response.html).

URL have to be valid or this will fail immediately.

Be cautious when making web requests; they take quite a bit of time. Only use them when necessary.

```rust
let url = "https://postman-echo.com/get";
let result = web::get(&url);

assert!( result.is_ok() );

if let Ok(response) = result {
    // Get the body from the response
    if let Ok(body) = response.text() {
        assert!( body.contains("postman-echo.com") );
    }
}
```

### `site_responds`
Returns true if a site responds with a success message. This will return false on 404 codes and other error codes.

```rust
let url = "https://postman-echo.com/get";

assert!( web::site_responds(url) );
```

### `post_json`
This posts data in JSON format to the given URL. The parameter you pass in must implement the [`Serialize`](https://serde.rs/derive.html) trait from [`serde`](https://serde.rs/).

```rust
let url = "https://postman-echo.com/post";

// Submission is serializable
let sub = Submission::new();

let result = web::post_json(url, &sub);

assert!( result.is_ok() );
```


### `post`
This is just like `post_json`, except it posts arbitrary string data. It sets the `CONTENT_TYPE` header to be `text/plain`.

```rust
let url = "https://postman-echo.com/post";

let data = "here's some data to post, wonder where it will go";

let result = web::post(url, data);
assert!( result.is_ok() );
```


### `get_ip`
This retrieves the public IP of the machine. This makes a web request, so it may take more time than you would expect. Returns `None` if it couldn't be retrieved or doesn't exist.

```rust
let IpAddr = web::get_ip();

assert!( IpAddr.is_some() );
if let Some(ip) = IpAddr {
    println!("My ip is: {}", ip);
}
```


***







# Command Line/Programs - `helpers::cli`
Functions and macros for command line interaction

### `prompt!` (macro)
This macro will prompt the user for input and try to cast it to the given type.

Whitespace around string ends will be trimmed.

> Warning! if the user enters something that can't be parsed into the type you specify, this will print an error message and *exit the current process*

```rust
use std::net::Ipv4Addr;

let string: String = prompt!("Enter a string: ", String);
let number: i64 = prompt!("Enter a number: ", i64);
let ip: Ipv4Addr = prompt!("Enter an IPv4 address: ", Ipv4Addr);
```

### `prompt` (function)
This is similar to the macro `prompt!`, but if the user enter invalid input it will print an error message and run again. This ensures you always get *something* from the user. However, it won't automatically cast to a type. It just returns a `String`, which you should cast manually.

Whitespace around the ends will be trimmed.

```rust
let input: String = prompt("Enter something: ");
```

### `Program`
Currently, this enum allows you to get the installed version of a program. The current programs supported are:
* Git
* Docker
* Docker-Compose
* Python
* Ruby

```rust
let version: Version = cli::Program::Git.version();

// If the program isn't installed, this will be None
assert!( version.is_some() );

// You can get the major, minor, and patch numbers of the version
assert!( version.unwrap().major() >= 1 );
```
