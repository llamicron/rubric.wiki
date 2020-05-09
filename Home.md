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

* `Criterion` - a bit of clerical data, and a "test", which is just a function that returns true or false. The `Criterion`'s test is the heart of the application. It's a function that *you* write.
* `Criteria` - A collection of `Criterion`s. It's pretty much just a bundle that makes it much easier to manage many criteria. I wouldn't recommend interacting with individual `Criterion`s on their own.
* Submission Server - just a web server that accepts `Submission`s as json data, then writes them to a file. You can start this server in one function call, all you need is a machine to run it on.
* `Submission` - This is a bundle of data that represents the results of grading the criteria. The data it carries is defined by you. It is sent back to the submission server (that you run). A `Submission` is graded "against" a set of `Criteria`.
* `helpers` - this is pretty self evident. It's a module (with submodules) that contains functions that easily accomplish tasks that you'll probably run into. Currently there are 3 helper modules, but more will be added:
  * `cli` - handles terminal operations like getting user input
  * `fs` - file system operations, like ensuring a file exists or contains something
  * `web` - make GET and POST web requests in one function call