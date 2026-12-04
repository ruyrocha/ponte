# ponte

A bridge between your machines, wherever they are :)

## What?

`ponte` is a mesh VPN in Go, using only the standard library. Every machine
gets a stable private address, and machines connect directly to each other
whenever the network allows, through home routers, mobile networks and
corporate firewalls. A small coordination server hands out keys and
addresses; traffic never goes through it.

## Why?

Tailscale made private networks feel like magic, and most of the magic is
NAT traversal. `ponte` rebuilds that magic in the open, with a lab that
shows exactly which networks it can cross and why.

## Hardcore feature

Two hard problems:

- **WireGuard from scratch:** the Noise_IKpsk2 handshake, Curve25519,
  ChaCha20-Poly1305 and BLAKE2s written by hand (not Go's crypto packages),
  cookie replies under load, key rotation and replay protection, on a TUN
  device
- **NAT traversal:** STUN-style endpoint discovery, simultaneous hole
  punching coordinated through the server, port prediction for hard NATs,
  and a relay fallback when nothing else works, switching to a direct path
  as soon as one opens

## Verifiable

- `ponte` completes handshakes and passes traffic with the official
  `wireguard-go` and the Linux kernel's WireGuard module, in both directions.
- The cryptographic primitives pass their RFC test vectors and Wycheproof.
- A NAT lab (simulated NATs covering the behaviors classified in RFC 4787,
  plus real home routers) publishes a matrix of every pair of NAT types,
  showing a direct connection wherever one is possible and the relay
  everywhere else.
- `iperf3` over a direct `ponte` link reaches at least 80% of the throughput
  of the kernel's WireGuard on the same machines.

## Scope

About 7 weeks: crypto primitives; Noise handshake and data path; TUN device;
coordination server; endpoint discovery and hole punching; relay; NAT lab and
interop tests.
