# Exponential backoff with jitter

```
src/lib.rs
```
Check the Rust backoff test beside the impl for working samples.

Small std-only delay calc with full jitter. One gotcha: without a max bound, full jitter still retries fast enough to flood a struggling endpoint.

Rust std lib only. No service, no external crate to pull.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No — `cargo run` and the key. `src/lib.rs` sends a plain HTTPS call, so no SDK to maintain. That's the whole dependency list for the demo.

**How much of this is reusable?**  
`src/lib.rs` is the only part worth copying. The rest just wires up a runnable example.