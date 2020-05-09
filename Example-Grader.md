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
    # this should be unique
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
extern crate lab_grader;

use lab_grader::*;

fn main() {
    let mut sub = Submission::from_data(data! {
        "name" => prompt!("Name: ", String),
        "id" => prompt!("ID: ", String),
        "github_username" => prompt!("Github username: ", String),
        "repo" => prompt!("Repository name: ", String)
    });

    let mut batch = match yaml!("criteria/batch.yml") {
        Ok(text) => Batch::from_yaml(text),
        Err(_) => panic!("Something went wrong! Couldn't read yaml data and build a batch")
    };
}
``` 

There's a lot of code there, so let's go through it. First, we pulled in the `lab_grader` crate in the first few lines. Within our `main` function, we defined a `Submission`. We built this submission from some data constructed with the `data!` macro. This just makes a key/value pair dataset (dictionary for Python people, associative array, etc. In Rust it's called a `HashMap`). In this data, we added some keys for data we think we'll need later.

All the values of the data in this case call `prompt!`, which asks the user for input from the terminal. You don't have to do this, you can put whatever you want in the data. `prompt!` is just an easy way to get data from your user. 

Now we have a submission, and attached to it is a data structure that holds the data we want. Later on, *all* of our criteria will have access to all of this data.

After that, we used `yaml!` to read in text from the `batch.yml` file we made a minute ago. We're using a [`match`](https://doc.rust-lang.org/stable/rust-by-example/flow_control/match.html) block, which is a Rust feature I won't go over here. It just deals with errors; if we were able to read from the file and build a `Batch`, return the batch. Otherwise, just crash.

Now we have a submission with data, and a batch of criteria. There's just a few more steps to go.

## Write the Tests
At this point, we have a `Batch` that contains 4 criteria, the 4 that we wrote in `yaml`. But these criteria don't have an attached *test*. A criterions test is simply a function that returns true or false if the criterion passed or not. We need to write a function for each of our criteria, then attach them to the right criterion.

Let's do one at a time. Outside `main()`, I'm going to write a function that will check our first criterion, which checks if Git is installed.

More coming soon...