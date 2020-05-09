<!-- TODO: Add a submission server section -->

Here's a complete example of a program using this library as of version 0.7.0. The specifics will no doubt change, but I'll try to keep this updated.

There's an `examples/` directory in the [Github repository](https://github.com/llamicron/lab_grader/tree/master/examples), and those will work standalone. It also contains the [final version](https://github.com/llamicron/lab_grader/blob/master/examples/github_wiki.rs) of the program we're creating here.

Also, this assumes you're a little familiar with Rust and have it installed, and are working on the nightly build. You can install it [here](https://www.rust-lang.org/tools/install), and you can switch to the nightly build with
```
rustup default nightly
```


> Note: It will be helpful to give the [terminology](https://github.com/llamicron/lab_grader/wiki#terminology) page a glance, it'll help you out here.

# Scenario
Let's say we're grading a lab where the students need to:
1. install Git
1. make a repository and initialize Git
1. make more than 2 commits
1. push the repo to Github

We want to check each of these steps and verify that they were actually performed, then assign a grade to the student and submit back to our server for us to verify. Let's say each step is worth 25 points, for a total of 100.

# Setup
First we need to create a project with
```
$ cargo create [project-name]
```
In your `Cargo.toml`, add the `lab_grader` dependency.
```toml
[dependencies]
lab_grader = "0.7" # or higher version, if available
```

You can run your grader with
```
$ cargo run
```
The first time you run, it'll need to compile all your dependencies which may take a while depending on your system. Subsequent runs will only compile the code that has changed.

It's a good idea to run your code periodically to make sure it compiles and you don't have errors. You may get warnings about unused code or similar along the way, that's fine until we get to the end.

# Defining Criteria
The first thing to do is define our criteria. This is a good first step because it helps you get a clear picture of what you're actually doing.

A single criterion is like a unit test. It should verify one thing. In this scenario, the criterion are pretty clearly defined, but it's up to you to split your assignment into criteria.

To define our criteria, we'll create a yaml file. I would recommend placing this in a `criteria/` directory, but you can put it anywhere. You can also name it anything. I called it `batch.yml`. Here's what our project directory looks like now:
```
.
├── Cargo.toml
├── criteria
│   └── batch.yml
└── src
    └── main.rs
```
Within `batch.yml`, we'll put the following fields.

See the [YAML Specification](https://github.com/llamicron/lab_grader/wiki/YAML-Specification) for what fields are allowed and required.

```yaml
# criteria/batch.yml

name: Batch 1
desc: Here's our first (and only) batch

criteria:
  Git installed:
    # this should be a unique string
    stub: git-installed
    worth: 25
    desc: Git should be installed and accessible
    messages: ["installed", "not installed"]

  Git initialized in repo:
    stub: git-init
    worth: 25
    desc: Current directory should have git initialized
    messages: ["initialized", "not initialized"]

  Commits present:
    stub: commits
    worth: 25
    desc: Current git repository should have more than 2 commits

  Repo pushed:
    stub: pushed
    worth: 25
    desc: Current git repository should be pushed to github
```
Now we have our criteria, we can dive into Rust and make everything work.


<!-- TODO: Split this -->
# Building the Submission and Criteria
In the `main.rs` file that `cargo` creates for us, we need to put some important things to make sure the `lab_grader` library (called a "crate") is available. We already added it as a dependency in `Cargo.toml`.

Then we're going to define a submission and build our criteria from our yaml file.

```rust
// src/main.rs

extern crate lab_grader;

use lab_grader::*;

fn main() {
    let mut sub = Submission::from_data(data! {
        "name"    => prompt!("Name: ", String),
        "id"      => prompt!("ID: ", String),
        "gh_name" => prompt!("Github username: ", String),
        "repo"    => prompt!("Repository name: ", String)
    });

    let mut batch = match yaml!("criteria/batch.yml") {
        Ok(text) => Batch::from_yaml(text),
        Err(_) => panic!("Something went wrong! Couldn't read yaml data and build a batch.")
    };
}
```

There's a lot of code there, so let's go through it.

First, we pulled in the `lab_grader` and used some of the items in it. In Rust, dependencies must be declared in your `Cargo.toml` like we did earlier, then declare it in `main.rs` with `extern crate`. Then we're free to use any items within it.

Within our `main` function, we defined a `Submission`. We built this submission from some data constructed with the `data!` macro. This just makes a key/value pair dataset (dictionary for Python people, associative array, etc. In Rust it's called a `HashMap`). In this data, we added some keys for data we think we'll need later.

All the values of the data in this case call `prompt!`, which asks the user for input from the terminal. You don't have to do this, you can put whatever you want in the data. `prompt!` is just an easy way to get data from your user.

> Sidenote about `prompt!`: it will ensure the user enters something that can be represented by the type you provide. If you entered `u32` instead of `String` for the second argument, it would fail unless they enter an unsigned 32 bit integer. However! the data in a submission must be a `String`, so we just pass in `String`


Now we have a submission with an attached data structure that holds the data we want. Later on, *all* of our criteria will have access to all of this data.

Finally, we used `yaml!` to read in text from the `batch.yml` file we made a minute ago. We're using a [`match`](https://doc.rust-lang.org/stable/rust-by-example/flow_control/match.html) block, which is a Rust feature I won't go over here. It just deals with errors; if we were able to read from the file and build a `Batch`, return the batch. Otherwise, just crash.

Now we have a submission with data, and a batch of criteria. There's just a few more steps to go.

# Completing the Criteria
At this point, we have a `Batch` that contains 4 criteria, the 4 that we wrote in `batch.yml`. But these criteria don't have an attached *test*. A criterion's test is simply a function that returns true or false if the criterion passed or not.

We're going to write a function dedicated to each of our criteria, then "attach" them where they belong.

Let's do one at a time. Outside `main()`, I'm going to write a function for our first criterion, which checks if Git is installed.

> **Important note:** every criterion's test *must* have the same signature, meaning they have to accept the same parameters and return the same type.


```rust
// Added this import
use std::process::Command;
use lab_grader::*;

// Naming the data parameter "_" because we don't need it in this case
// We still must accept the data, even if we don't use it
fn confirm_git_installed(_: &TestData) -> bool {
    let out = Command::new("sh")
        .arg("-c")
        .arg("git --version")
        .output()
        .expect("Couldn't run subcommand");

    out.stdout.len() > 0
}
```

## Writing the Function
First we added an import at the top for the `std::process::Command` struct that allows us to run a command as if we were at the command line. We need this struct in the test we wrote, so we imported it now. It's really useful and you should [read about it](https://doc.rust-lang.org/std/process/struct.Command.html).

Then we added a function that serves as a test for one of our criteria. This test runs the command `git --version`, then just returns true if `stdout` has any content (if git wasn't installed, it would print an error to `stderr`, not `stdout`).

Notice that this test has the following signature
```rust
fn func_name(data: &TestData) -> bool
```

Every test function must have this signature. This way, every criterion's test behaves in a predictable way. This `&TestData` parameter is meant to be the same data we created and attached to the submission. Any of that data is accessible from within the function we wrote. We'll use some in a later test.

If you don't need any data in your test (like in the test we just wrote), we can name the parameter an underscore (`_`) to tell Rust that we're not going to use it.

## Attaching the Test
We need to connect the dots between the function we wrote and the criteria we defined in `batch.yml`. To do this we call `batch.attach()`.

`attach()` takes 2 parameters:
1. a `stub` -  a string, which is the unique `stub` we gave each criterion. That's why these have to be unique.
2. a function, wrapped in a `Box`. A `Box` is a special Rust type, and in this case it just allows us to bundle up our function and pass it around.

We attach the test we just wrote to the proper criterion like this
```rust
batch.attach("git-installed", Box::new(confirm_git_installed));
```

Inside the `Box`, we put our function name. Notice that the function is not called (it's just `foo`, not `foo()`). We don't want to call the function *now* when we attach, we want to call the function when we grade the criteria. We just pass into the `Box` the name of the function, without parentheses.

Anytime we write a new function to test a criterion, we need to attach it like we did with this one.

# Repeating the Process

Now we're going to repeat the same process above for the remaining 3 criteria: write a test, then attach it. I'm going to write some code for the remaining 3 tests and put the entire `main.rs` file here so you can read through it. Try to read through each function and see what it's doing.

***

```rust
// src/main.rs

extern crate lab_grader;

use std::process::Command;
use lab_grader::*;


// Naming the data parameter "_" because we don't need it in this case
fn confirm_git_installed(_: &TestData) -> bool {
    let out = Command::new("sh")
        .arg("-c")
        .arg("git --version")
        .output()
        .expect("Couldn't run subcommand");

    out.stdout.len() > 0
}


fn confirm_git_init(_: &TestData) -> bool {
    // This is a filesystem helper that this crate provides
    // also works on directories
    helpers::fs::file_exists(".git/")
}


fn confirm_enough_commits(_: &TestData) -> bool {
    // Run the git command to list commit count
    let out = Command::new("sh")
        .arg("-c")
        .arg("git rev-list --all --count")
        .output()
        .expect("Couldn't run subcommand");

    // If the command returns something
    if let Ok(string) = String::from_utf8(out.stdout) {
        // And if we could parse a number from it
        if let Ok(num) = string.trim().parse::<u64>() {
            return num > 2;
        }
    }

    false
}


// We do need the data this time, so we'll name it
fn confirm_repo_pushed(data: &TestData) -> bool {
    // Format the url to check
    let url = format!("https://github.com/{}/{}/", data["gh_name"], data["repo"]);
    // Another helper function
    web::site_responds(&url)
}


fn main() {
    let mut sub = Submission::from_data(data! {
        "name"    => prompt!("Name: ", String),
        "id"      => prompt!("ID: ", String),
        "gh_name" => prompt!("Github username: ", String),
        "repo"    => prompt!("Repository name: ", String)
    });


    let mut batch = match yaml!("criteria/batch.yml") {
        Ok(text) => Batch::from_yaml(text),
        Err(_) => panic!("Something went wrong! Couldn't read yaml data and build a batch")
    };

    batch.attach("git-installed", Box::new(confirm_git_installed));
    batch.attach("git-init", Box::new(confirm_git_init));
    batch.attach("commits", Box::new(confirm_enough_commits));
    batch.attach("pushed", Box::new(confirm_repo_pushed));
}
```

***

I added 3 more tests and attached them where they belong. As you can see, each test is pretty simple. A lot of the time, there's a helper to do exactly what you want. I like to try to keep criterion very small. It's better for the student, as they will have a better idea of what's wrong and how to fix it.


# Grading
After we write the remaining tests, it's time to grade. To grade the submission against the criteria, we'll add the following lines just after the section where we attached our functions
```rust
// Grade the submission against the batch's criteria
sub.grade_against(&mut batch.criteria);
// Print the batch
println!("{}", batch);
```


This runs *all* the criteria tests, passing into them the data that we attached to the submission earlier. For every criterion that passed, it added it's worth to the submissions `grade` field.


Go ahead and run the program with `cargo run` and see what happens. If you don't get any compiling errors, enter the information it asks for. Here's what I see...

![Grading output](https://i.imgur.com/Ifdl0Cc.png)


> *Note:* I'm running on a unix-based system. If you're on windows, the "git installed" criterion will probably fail. I'm working on a cross-platform command runner that will solve this, otherwise it's an additional ~5 lines of code.

# Submitting
Once we grade, we can submit the submission. We can submit with a helper function from the `web` module.
```rust
let url = format!("http://0.0.0.0:8080/submit");
if web::post_json(&url, &sub).is_ok() {
  println!("Submission sent and recieved!");
} else {
  println!("Submission could not be sent.");
}
```

This will post the submission in JSON format to the url you provide. This is intended to be used with the "submission server", which is built into this library. I won't go over how to run the server here, but it's pretty easy. It's only one line of code, but we'd have to go through command line arguments and this guide is already long enough. There's an [example submission server](https://github.com/llamicron/lab_grader/blob/master/examples/submission_server.rs) on Github.


## One last important thing
When you're running your program, you're compiling in `debug` mode. When doing this, the grader reads the yaml data from the filesystem. However, when distributing the compiled executable to your users, you don't want to have to send that file with it. You probably want to keep it private as well.

If you compile for `release` instead, it will embed the yaml file into the executable. The `release` executable is also *significantly* smaller than the debug executable, which is good when you want to send it to your users.

The bottom line is, compile with
```
$ cargo build --release
```
and get the executable from `target/release/[your_grader]` when distributing.

# Wrapping up
Take a look at the [`examples/`](https://github.com/llamicron/lab_grader/tree/master/examples) directory on Github for more in depth example, including an example of the submission server. If you clone the repository, you can run each example with

```
cargo run --example [example name]
```

The examples directory linked above also has the complete `main.rs` and `batch.yml` files we just made, except it's called `github_wiki.rs`.

You can read more about this project here on the Github wiki, and read more [detailed documentation](https://docs.rs/lab_grader/) on docs.rs.

