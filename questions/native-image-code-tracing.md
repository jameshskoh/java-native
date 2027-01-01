---
status: partial
raised-in: 0-hello-world
---
# How does native-image trace which code goes into the binary?

**Context:** I assumed native Java links code by tracing imports, and that this works until reflection is used. The tracing turned out to be more intricate than that. It matters because whatever the tracing misses is missing from the binary.

## Answer so far

- [unverified] It follows reachable code (methods, fields and types) from entry points such as `main`, not imports. An imported class that is never used is left out.
- [unverified] It can resolve simple reflection by itself, such as `Class.forName("com.example.Foo")` with a constant string. It needs help when the name is only known at runtime.

## Next steps

- Find out how it decides which implementations of an interface are reachable.
- Try `Class.forName` in hello-world with a constant name, then with a name from the command line, and compare.
- Find out what else it can't follow besides reflection, e.g. resources, proxies, serialization and JNI.

## References

- Related: [How do you tell native-image about reflection it can't trace?](reflection-metadata.md)
