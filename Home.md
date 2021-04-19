# What is Rust?
   Rust is open source, System programming language that helps to write more reliable and fast software. Rust provides control over low level details such as Memory management in combination with high level details such as Iteration and interfaces. This reduce the undesired behavior associated with low level language like C and C++.

Rust also offer some other advantages like.
* Type Safety 
* Memory safe
* Data race-free(Basically it means multi part of the app does not mutate same value at same time)
* Zero cost abstraction
* Minimal runtime

# What is cargo?
 To compile rust we will use

 ` rustc filename.rs`

 While this is fine for this small program. almost no program use the rust compiler directly. Instead they use Rust build tool and dependency manager,cargo.

Cargo will do lots of thing for us:

* Creating new project with simple command `cargo new`.
* Build your project with `cargo build`.
* Building and running project with `cargo run`.
* Testing project `cargo test`.
* Checking project type check `cargo check`.
* Building documentation for project with `cargo doc`.
* Publishing a library to crates.io with `cargo publish`.
