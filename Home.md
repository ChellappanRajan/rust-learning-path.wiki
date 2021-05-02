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

# Core Data Types
 Rust is statically typed language which means it must know what type of variable at a compile time.
 Basically most of the time compiler will infer the type based on the value we use. Rust has
 
 ## Integer 

        An integer is a number without any fraction.

        `let a: i8 = 10; i=signed, 8-bits = (0 - 2^(N-1) - 1)->(0 - 255)`
        `let b: u8 = 20; u=unsigned, 8bits = (-2^(N-1) ... 2^(N-1)) -> (-128 - 127)`
    
 ## Floating

        Number with decimal points, There are two types which are f32,f64

       `let a_float: f32 = 2.5;`

## Boolean
         Boolean will have two possible values true or false.
        
         `let a_bool = true;`
       
## The Character Type
        Rust also has primitive alphabetic type

        ` let a_char = 'a';`




# Scopes and Shadowing
  The variable in rust have scope, they only accessible inside curly braces.

   `{      `
     `let a = 5;`
   `} //a scoped end here if we try to access a outside this scope we will get error`

## Shadowing
  We can define variable name same with previous defined name which is called shadowing.

     
`  fn shadowing(){`
   `let a = 10;`
   `{`
    `let a = 20;`
    `println!("{}",a);`
   `}`
  `}`
 
  
 
     
# Generic data types
 Generic data type is a type that is defined interms of others. Rather than specifying specific type like string or int, we would define generic type. 

      When we define Generic type it will help us to access inner method and properties of defined data type.
                


