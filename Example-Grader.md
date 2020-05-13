<!-- TODO: Add a submission server section -->

Here's a complete example of a program using this library as of version 0.8.2. The specifics will no doubt change, but I'll try to keep this updated.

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
lab_grader = "0.8.2"
```

You can run your grader with
```
$ cargo run
```
The first time you run, it'll need to compile all your dependencies which may take a while depending on your system. Subsequent runs will only compile the code that has changed.

It's a good idea to run your code periodically to make sure it compiles and you don't have errors. You may get warnings about unused code or similar along the way, that's fine until we get to the end.






# Defining Criteria
Before we write any Rust, we define our criteria. This is a good first step because it helps you get a clear picture of what you're actually doing.

A single criterion is like a unit test. It should verify one thing. In this scenario, the criterion are pretty clearly defined, but it's up to you to split your assignment into criteria.

To define our criteria, we'll create a yaml file. While technically you can name this file anything and place it anywhere, it's a very good idea to make a `criteria/` dfirectory and name your file the same as the batch name. For now, we'll just call it `batch.yml`.

```
.
├── Cargo.toml
├── criteria
│   └── batch.yml
└── src
    └── main.rs
```

Now we're going to put some `yaml` in here. The data you should put in here is defined in the [YAML Specification](https://github.com/llamicron/lab_grader/wiki/YAML-Specification).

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

> Note: The only required fields are the criterion name and `worth`. The `stub` will be generated from the name, lowercased and whitespace replaced with "`-`". But it's good practice to be explicit about the other parameters.

Now we have our criteria, we can dive into Rust and make everything work.


<!-- TODO: Split this -->
# Building the Submission

In the `main.rs` file, we need to put some important things to make sure the `lab_grader` crate is available. We already added it as a dependency in `Cargo.toml`.

Then we're going to define a submission, which is the bundle of data that is sent back to you after it's graded.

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
}
```

First, we brought in the `lab_grader` crate, then used all the items in the "root" of that crate. I've put all the items you'll need in the root, so you can just import all with `*`.

Then we defined a `Submission`. We built this submission from some data constructed with the `data!` macro. This just makes a key/value pair dataset (dictionary for Python people, associative array, etc. In Rust it's called a `HashMap`). In this data, we added some keys for data we think we'll need later.

All the values of the data in this case call `prompt!`, which asks the user for input from the terminal. You don't have to do this, you can put whatever you want in the data. `prompt!` is just an easy way to get data from your user.

All the data you're going to want sent back to you should be declared in the submission's data. By default it includes:
* the numerical grade
* a timestamp (timezone of the sender)
* 2 lists of the passed and failed criterion

Now we have a submission with an attached data structure that holds the data we want. Later on, all of our criteria will have access to all of this data.

# Building the Batch of Criteria
After we define the submission, we need to build a `Batch` from the `yaml` we just wrote. Here's how we do this

```rust
let mut batch = match yaml!("github.yml") {
    Ok(text) => Batch::from_yaml(text),
    Err(_) => panic!("couldn't read yaml data and build a batch")
};
```

We're calling `match` (a Rust feature) on the `yaml!` macro. This macro loads yaml data from a file. If it's successful, we'll build a `Batch` from that data. Otherwise, we'll `panic!` (crash) with an error message.

When you compile in release, the `yaml` data is embedded in the executable. This means that when you compile, if the yaml data is successfully parsed into a `Batch` when you compile, it's guaranteed to not crash when running it later.




# Completing the Criteria
At this point, we have a `Batch` that contains 4 criteria, the 4 that we wrote in `batch.yml`. But these criteria don't have an attached *test*. A criterion's test is simply a function that returns true or false if the criterion passed or not.

We're going to write a function dedicated to each of our criteria, then "attach" them where they belong.

## Writing the Function
Let's do one at a time. Outside `main()`, I'm going to write a function for our first criterion, which checks if Git is installed.

```rust
// Naming the data parameter "_" because we don't need it in this case
fn confirm_git_installed(_: &TestData) -> bool {
    cli::Program::Git.version().is_some()
}
```

We just wrote a function that serves as the test for one of our criteria. In this case, we were just checking if Git is installed. The [`helpers::cli`](crate::helpers::cli) module provides an easy way for us to do this. We're just returning if the version number is found, meaning it's installed.

Notice that this test has the following signature
> `fn func_name(data: &TestData) -> bool`

Every tests function must have this signature. This way, every criterion's test behaves in a predictable way. This `&TestData` parameter is meant to be the same data we created and attached to the submission. Any of that data is accessible from within the function we wrote. We'll use some in a later test.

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
Once we grade, we can send the submission. We can submit with a helper function from the `web` module.
```rust
let url = "http://0.0.0.0:8080/submit";
if web::post_json(url, &sub).is_ok() {
  println!("Submission sent and recieved!");
} else {
  println!("Submission could not be sent.");
}
```

Here, we're submitting the submission, then printing a success or error message if the request succeeded or not. But where are we submitting to?

## Starting the Server
The submissions are meant to be sent to a "submission server", running on some server that you host. In this case, we're just going to run it locally to test, but you should set this up with a publicly accessible IP or address.

Let's add a small block of code at the beginning of our `main()` function

```rust
fn main() {
    // Get command line args as a vector
    let args: Vec<String> = std::env::args().collect();

    if args.len() == 2 && args[1] == "server" {
        Submission::server(8080);
    }

    // ...
}
```

This will run the submission server if you run the program with the `server` argument. Open two terminals and run one with the `server` arg to start the server, then run the grader in the other terminal. You should see some server output, and a `submission.csv` file should be created with a record of the submission.

> Note: when running the submission server, you'll want to keep it running on your server after you log out. I like to use [nohup](https://linux.die.net/man/1/nohup) on linux servers to keep it running.

# One last important thing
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

The examples directory linked above also has the complete `main.rs` and `batch.yml` files we just made, except it's called `github_wiki.rs` and `github.yml`.

You can read more about this project here on the Github wiki, and read more [detailed documentation](https://docs.rs/lab_grader/) on docs.rs.

