Debugging RefCell borrow errors:
```
cargo +nightly run --target=x86_64-apple-darwin -Zbuild-std -Zbuild-std-features=core/debug_refcell [...arguments]
```