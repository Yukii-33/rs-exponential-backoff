# Exponential backoff with jitter

```
src/lib.rs
```
Run the Rust Exponential Backoff test next to the implementation for concrete examples.

Tiny, dependency-free exponential-backoff delay calculator with full jitter.

Rust Exponential Backoff uses only the rust standard library; there is no service or dependency to install.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No — `cargo run` and the key. `src/lib.rs` wraps the call in an ordinary HTTPS request, so there is no SDK to install or keep in sync. For a backoff example that is the entire dependency story.

**How much of this is reusable?**  
`src/lib.rs` is the only part worth copying; everything else exists to make the example runnable on its own.
