# Port Sniffer

A fast multi-threaded TCP port scanner written in Rust.

## What it does

Scans TCP ports on a target IP address to find which ports are open. Uses multiple threads to scan faster.

## Usage

Scan with default 4 threads:
```bash
cargo run <ip_address>
cargo run 192.168.1.1
```

Scan with custom thread count:
```bash
cargo run -- -j <threads> <ip_address>
cargo run -- -j 100 192.168.1.1
```

Show help:
```bash
cargo run -- -h
```

## Examples

Scan localhost:
```bash
cargo run -- -j 50 127.0.0.1
```

Scan a remote server:
```bash
cargo run -- -j 200 103.110.16.57
```

## How it works

- Divides port range (1-65535) among threads
- Each thread scans its assigned ports in parallel
- Connection timeout set to 200ms per port
- Displays all open ports at the end

## Building

```bash
cargo build --release
./target/release/Port_Sniffer -j 100 127.0.0.1
```

## Note

- Higher thread counts = faster scanning, but may trigger rate limits or firewalls
- Some networks block port scanning - use responsibly
- Only scan systems you own or have permission to test
