CA3 Reflection
1. Short-circuiting and and or
In src/interpreter.rs (lines 194, 201), and and or return the actual deciding Value rather than a boolean, using src/value.rs:24 where only nil and false are falsey. Consequently, nil or "fallback" yields "fallback", and 0 and 1 evaluates to 1 since 0 is truthy. Forcing boolean returns would pass simple if condition checks but fail when printing "fallback" or performing arithmetic on 1.

2. Resolution and scope cleanup
src/resolver.rs:88 resolves local slots so src/compiler.rs:173 can emit GET_LOCAL for direct frame-offset reads in src/vm.rs:90, avoiding runtime lookups. When exiting a block, src/compiler.rs:280 emits a POP per local. Omitting a POP leaves stale values on the stack, corrupting subsequent slots—a bug caught by the phase-4 VM tests, whereas phase-3 tree-walking (src/environment.rs:86) simply drops the scope map.

3. Extension and implementation history
I have not implemented the required extension yet; src/token.rs, src/parser.rs, and tests/extension/ lack extension code or fix-history commits.
