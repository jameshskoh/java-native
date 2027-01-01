---
status: partial
raised-in: 0-hello-world
---
# What does native-maven-plugin do beyond running native-image?

**Context:** `native-maven-plugin` is the only native-specific piece in the hello-world POC. My guess is that it wraps the native build and also detects the annotations etc. that reflection needs, but I haven't looked closely. I'm trusting it without knowing the mechanism.

## Answer so far

- [verified] It isn't required for a native build: the POC's deploy README also builds a Linux binary by calling `native-image` directly on the plain jar.
- [verified] It downloads a repository of ready-made reachability metadata for third-party libraries. It is unpacked under `target/graalvm-reachability-metadata`, even for hello-world, which has no dependencies.
- [verified] It has other goals, e.g. native tests, merging tracing agent output, and generating resource metadata (from the goal list in the plugin's descriptor).
- [unverified] Finding reachable code and reading the metadata is done by `native-image` itself. The plugin only assembles the classpath and arguments.

## Next steps

- Use the plugin's `write-args-file` goal to see exactly what it passes to `native-image`.

## References

- Related: [How does native-image trace which code goes into the binary?](native-image-code-tracing.md)
- Related: [How do you tell native-image about reflection it can't trace?](reflection-metadata.md)
