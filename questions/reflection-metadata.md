---
status: partial
raised-in: 1-hello-spring-boot
---
# How do you tell native-image about reflection it can't trace?

**Context:** I thought dependencies used by reflection needed annotations to be linked up, and wondered whether XML or YAML could do it too. The native format turned out to be JSON, and I want to know how it works and who writes it.

## Answer so far

- [verified] Spring's `process-aot` generates a `reachability-metadata.json` under `META-INF/native-image/`. Its `reflection` section lists types, along with the methods or constructors to keep (read from the POC's build output).
- [verified] `native-maven-plugin` downloads a shared repository of these JSON files for third-party libraries.
- [unverified] The file can also be written by hand, recorded by GraalVM's tracing agent while the app runs on the JVM, or shipped inside a library's jar.
- [unverified] Annotations are a framework feature on top: Spring's `@RegisterReflectionForBinding`, for example, ends up as entries in the JSON.

## Next steps

- Break hello-world with a reflective call that can't be traced, then fix it with a handwritten JSON file.
- Run the tracing agent on the same case and compare its output. Check what happens to code paths that weren't exercised during the run.
- Find out what the error looks like at runtime when an entry is missing.

## References

- Related: [How does native-image trace which code goes into the binary?](native-image-code-tracing.md)
