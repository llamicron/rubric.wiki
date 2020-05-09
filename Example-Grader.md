Here's a minimal example as of ~v0.7.0. The specifics will no doubt change, so this code may not work out of the box, *but* there's an `examples/` directory in the [Github repository](https://github.com/llamicron/lab_grader/tree/master/examples), and those will work standalone.

Also, this assumes you're a little familiar with Rust and have it installed, and are working on the nightly build. You can install it [here](https://www.rust-lang.org/tools/install).

***

**Scenario:** Let's say we're grading a lab where the students need to:
1. install Git
1. make a repository and initialize Git
1. make more than 2 commits
1. push the repo to Github

We want to check each of these steps and verify that they were actually performed, then assign a grade to the student and submit back to our server for us to verify. Let's say each step is worth 25 points, for a total of 100.

## Setup
First we need to create a project with `cargo create [project-name]`. In `Cargo.toml`, add the `lab_grader` dependency.
```toml
[dependencies]
lab_grader = "0.7" # or higher version, if available
```

## Defining Criteria
Next, we need to define our criteria. To do this, we'll create a `batch.yml` file. I would recommend placing this in a `criteria/` directory, but you can put it anywhere. You can also name it anything. Here's what our project directory looks like now:
```
.
├── Cargo.toml
├── criteria
│   └── batch.yml
└── src
    └── main.rs
```
Within `batch.yml`, we'll put the following fields. See the [YAML Specification](https://github.com/llamicron/lab_grader/wiki/YAML-Specification) for what fields are allowed and required.
```yaml
name: Batch 1
desc: Here's our first (and only) batch

criteria:
  "Git installed":
    stub: git-installed
    worth: 25
    desc: Git should be installed and accessible
    messages: ["installed", "not installed"]

  "Git initialized in repo":
    stub: git-init
    worth: 25
    desc: Current directory should have git initialized
    messages: ["initialized", "not initialized"]

  "Commits present":
    stub: commits
    worth: 25
    desc: Current git repository should have more than 2 commits

  "Repo pushed":
    stub: pushed
    worth: 25
    desc: Current git repository should be pushed to github
```
Now we have our criteria, we can dive into Rust and make everything work.

## Building the Submission and Criteria
In the `main.rs` file that `cargo` creates for us, we need to put some important things to make sure the `lab_grader` library (called a "crate") is available. We already added it as a dependency in `Cargo.toml`

Then we're going to define a submission and build our criteria from our yaml file.

`main.rs`
```rust
// Pull in the lab_grader crate
extern crate lab_grader;

// This brings a lot of structs and method into scope from the crate
// We'll use them all soon
use lab_grader::*;

fn main() {
    // Make a new, mutable submission from a set of data
    // The data! macro builds a data set
    // the prompt! macro asks for user input
    let mut sub = Submission::from_data(data! {
        // Ask the use for their name, ensure it's a String
        "name" => prompt!("Name: ", String),
        // Ask them for their ID
        "id" => prompt!("ID: ", String),
        // Ask for their Github username
        // We'll need it later
        "github_username" => prompt!("Github username: ", String),
        // Ask for their repository name
        "repo" => prompt!("Repository name: ", String)
    });

    // Make a mutable batch
    let mut batch = match yaml!("criteria/batch.yml") {
        // If everything is ok, make a batch
        Ok(text) => Batch::from_yaml(text),
        // Otherwise something went wrong, crash
        Err(_) => panic!("Something went wrong! Couldn't read yaml data and build a batch")
    };
}
``` 