# Quickstart

You can find the package on [crates.io](https://crates.io/crates/f1-2022-udp-server).  
You can use this package by adding the following line to your Cargo.toml dependencies.  
```toml
f1-2022-udp-server = "0.1.1"
```

You can create and start your UDP server with our default address or the default we've set.
```rust
use f1_2022_udp_server::server::Server;

// Default address (0.0.0.0:25123)
let server = Server::new()?;

// Or a custom address.
let server = Server::new_with_address()?;

// Then start your server with start.
server.start();
```
<br>
## Listen to events
To listen to events you can create a function with the following structure:
```rust
fn handle_session_history(data: &PacketSessionHistory) {
    // Whatever you want to do with the info.
}
```

Then register your listener with the following statement:
```rust
PacketSessionHistory::listen(handle_session_history);
```
<br>
All the different packets can be found in [the spec sheet from EA](https://answers.ea.com/t5/General-Discussion/F1-22-UDP-Specification/td-p/11551274)