# Rust Lab Grader
Take a look at the readme for a brief introduction to what this application does. Here, I'll go into more detail about the intended process for this application.

The Github wiki that you're looking at is intended to be a high level overview to help authors write graders. If you need specific help about the code, you can always look at the [documentation](https://docs.rs/lab_grader/) on docs.rs.

## Use Case
You should know that this program was intended for a technology management class. During the labs, the students would be managing Azure VMs, using software like Docker, Git and Github, etc. They were acting as SysAdmins, doing all the regular SysAdmin stuff. We needed a way to check each student's (60+) work on their VM or development machines. This poses a unique challenge. How do you get proof that every student has the right version of Python installed, or has a web server running on the right port? There's lots of different possibilities.

My original solution was to write a [Rust](https://www.rust-lang.org/) program that checked everything and sent the results back to us. It wasn't modular or reusable; it was very much a bodge that was intended to work once. But after I wrote the fourth lab grader and prepared to write one to grade the final exam, I realized that I needed to set this in stone.

This library was the outcome. It's a glorified task-runner, but it's actually kind of cool. If you have any need of running a lot of commands, checking web sites and APIs, examining the file system, or performing *anything* across *a lot* of machines and getting a report from each one, then this library is for you.

## Terminology
Here's a list of the terminology that I use throughout the program. This will help you understand exactly what's going on. It's pretty straightforward anyway but I'd rather be explicit about this.

If a term is formatted `like this`, that means it's represented in code as a struct or module of the same name.

* Grader - The program you're writing when you define criteria. "Grader" may not be the best term for your use case, but it's how I use this library.

* `Criterion` - a bit of clerical data, and a "test", which is just a function that returns true or false. The `Criterion`'s test is the heart of the application. It's a function that *you* write. `Criterion`s don't hold data about the environment they are running on (a `Submission` does), only information about itself. Data can be passed into (from a `Submission`) the `Criterion`s test, but the criterion itself doesn't store it.

* `Criteria` - A collection of `Criterion`s. It's pretty much just a bundle that makes it much easier to manage many criteria. I wouldn't recommend interacting with individual `Criterion`s on their own.

* `Batch` - a batch is basically just a wrapper around a `Criteria`, which itself is a list of `Criterion`s. This is the highest level of abstraction. You may want to run your tests in phases, or batches. Each `yaml` file that you define later on is a single batch. 1 `yaml` file = 1 `Batch`.

* Submission Server - just a web server that accepts `Submission`s as json data, then writes them to a file. You can start this server in one function call, all you need is a machine to run it on.

* `Submission` - This is a bundle of data that represents the results of grading the criteria. The data it carries is defined by you. It is sent back to the submission server (that you run). A `Submission` is graded "against" a set of `Criteria`. *Any* data that you need in *any* criterion should be in here.

* `helpers` - this is pretty self evident. It's a module (with submodules) that contains functions that easily accomplish tasks that you'll probably run into. Currently there are 3 helper modules, but more will be added:
  * `cli` - handles terminal operations like getting user input
  * `fs` - file system operations, like ensuring a file exists or contains something
  * `web` - make GET and POST web requests in one function call

As I said in the "Use Case" section, this was originally intended to grade TCMG labs. As a consequence, there may be some academia-oriented terminology in here. Originally, the `Submission` type had a mandatory student ID and name field, but I've removed those to make it more flexible. I'm trying to remove anything that would limit this application to just that use case. You may be using this for something other that what it was intended, which is fantastic.


## Process
The general process for writing a grader is this
1. Define your `Criteria` - this is done mostly in a `yaml` file, then partially from within rust. You'll write all the details about your criteria in a `yaml` file, then you'll write the test (a function) of each criterion from within your Rust program.

1. Build your `Criteria` - from within Rust, you'll load your `yaml` data into a `Criteria` bundle, then "attach" each criterion's test that you wrote above onto the criterion. This is where the Rust functions and the criteria definitions from the yaml data meet to form a full criteria list.

1. Define a `Submission` - any data that would be needed inside any criterion is stored here, and all of this data is sent back to the submission server. That's why it's called a submission. Example of the data you might want are: users (students) name and ID, IP address of the client, various system information about the client, timestamp, etc.

1. Grade the `Submission` against the `Criteria` - this is done with one function call

1. Submit the `Submission` - this is done by POSTing the data (with the web helper module). Again, one function call.

All of that might seem intensive, but it's pretty easy once you do it. 