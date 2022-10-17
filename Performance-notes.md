```
- look at making ResolveNameNameHelper (and maybe some StringOrRcNode's) not need allocated String?
- is there a way to avoid the memory-moving costs of the Node/Symbol/Type Rc-wrapping? Per https://github.com/kvark/copyless/issues/22, if Box::new() allocates directly on the heap (but Rc::new() doesn't?) then could in theory put all of the contents of
those types inside Box's and make the memory-moving a lot cheaper?
- looks like TypeMapper copying is expensive, should update to use Rc<TypeMapper> instead
- I see get_symbol_links() costing memory-moving time, if this is presumably from RefCell::new() moving the newly created SymbolLinks then again presumably could do a Box::default() for a Box<SymbolLinks> so Rc<RefCell<Box<SymbolLinks>>> instead?
- could create_symbol() possibly take a Cow<'static, str> instead of a __String/String?
- look at why bind_anonymous_declaration() needs an owned String argument?
- look at get_encoded_root_length() which looks like it's doing Vec reallocation
- look at making some of the scanner helpers eg .get_token_text() not allocate?
- look at intern_identifier() - do these really want to be Rc<String>'s?
- look at text_substring(), it's doing a lot of Vec allocation?
```