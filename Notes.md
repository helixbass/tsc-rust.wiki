Debugging RefCell borrow errors:
```
cargo +nightly run --target=x86_64-apple-darwin -Zbuild-std -Zbuild-std-features=core/debug_refcell [...arguments]
```

```
To debug-log: Debug.log('...')
To debug-log objects: eg Debug.log(`reportErrorResults: ${require('util').inspect(source)}`)
Testing manually: from ../test-typescript, running eg `yarn tsc tmp.tsx`
  (where in `test-typescript/node_modules/.bin/tsc` it's doing `require('../../../../TypeScript/built/local/tsc.js')`)
Debugging:
  node debug node_modules/.bin/tsc [...]
  entering "cont" should continue until hits `debugger;` statement
  entering "bt" prints backtrace
Recompiling: yarn build:compiler
  - watch and just recompile tsc: yarn gulp watch-tsc

Running against a project:
node --inspect-brk /Users/jrosse/prj/test-typescript/node_modules/.bin/tsc
/Users/jrosse/prj/tsc-rust/target/debug/tsc-rust
RUST_BACKTRACE=1 /Users/jrosse/prj/tsc-rust/target/debug/tsc-rust
rust-lldb /Users/jrosse/prj/tsc-rust/target/debug/tsc-rust
```