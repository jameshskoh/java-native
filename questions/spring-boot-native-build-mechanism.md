---
status: partial
raised-in: 1-hello-spring-boot
---
# What does Spring Boot do in a native build before native-image runs?

**Context:** The Spring Boot POC hides more than hello-world does. `spring-boot-maven-plugin` seems to bring in native handling by itself (`process-aot`?) and then leave the rest to `native-maven-plugin`. I don't know what it actually does, or whether it handles anything else.

## Answer so far

- [verified] `spring-boot-maven-plugin` doesn't call `native-maven-plugin`. The `native` profile inherited from `spring-boot-starter-parent` configures both, adding `process-aot` to the first and `add-reachability-metadata` to the second (read from the parent POM).
- [verified] `process-aot` does work of its own. Under `target/spring-aot` it leaves generated Java code that registers the beans, the compiled classes, and `native-image` configuration, including a `reachability-metadata.json`.
- [unverified] `process-aot` starts the application far enough to work out its beans, without creating them, so bean conditions are fixed at build time.

## Next steps

- Read the generated sources for `Main` and compare them with what Spring does at startup on the JVM.
- Find out what fixing the beans at build time rules out, e.g. switching profiles at runtime.

## References

- Related: [What does native-maven-plugin do beyond running native-image?](native-maven-plugin-mechanism.md)
