# Building and deploying hello-native

Run every command from the project folder (the one with `pom.xml`).

| I want | Use |
|---|---|
| A binary for the machine I'm on | [1. Native build](#1-native-build) |
| A Linux binary, built on a Mac | [2. Linux binary from a Mac](#2-linux-binary-from-a-mac) |
| A Docker image | [3. Docker image](#3-docker-image) |

`native-image` can't cross-compile. The binary always matches the operating system and CPU type it was built on: a Mac build gives a Mac binary, a Linux build gives a Linux binary. Sections 2 and 3 get around this by building inside a Linux container.

## 1. Native build

You need:

- Maven.
- A GraalVM 25 JDK, with `GRAALVM_HOME` set to its home folder. Your default JDK can stay as it is.
- A C toolchain: `xcode-select --install` on macOS, or `sudo apt-get install build-essential zlib1g-dev` on Debian and Ubuntu.

With GraalVM from Homebrew on an Apple Silicon Mac:

```bash
export GRAALVM_HOME=/opt/homebrew/opt/graalvm/libexec/graalvm.jdk/Contents/Home
```

Build and run:

```bash
mvn -Pnative package
./target/hello Jimmy    # Hello, Jimmy!
```

Without `-Pnative`, Maven only builds the normal jar.

**Building on a Raspberry Pi 4B, or for one:** run `export NATIVE_IMAGE_OPTIONS=-march=compatibility` first. By default GraalVM targets ARMv8.1, but the Pi 4B's CPU is ARMv8.0.

## 2. Linux binary from a Mac

You need Maven and a running Docker. With Colima:

```bash
colima start --cpu 4 --memory 6
```

Build the jar on the Mac, then compile it to a Linux binary in a GraalVM container:

```bash
mvn package
mkdir -p target/linux-arm64
docker run --rm -v "$PWD/target":/app -w /app \
  ghcr.io/graalvm/native-image-community:25-ol9 \
  -march=compatibility \
  -cp hello-native-1.0.0.jar -o linux-arm64/hello com.example.Main
```

The jar is the same on every system, so it can be built on the Mac. Only the second step has to run on Linux.

Check the result in a plain Debian container, which has no Java:

```bash
docker run --rm -v "$PWD/target/linux-arm64":/app debian:12-slim /app/hello Jimmy
```

- **CPU type:** an Apple Silicon Mac gives an ARM64 binary, for 64-bit ARM Linux only. For x86-64 Linux, build on an x86-64 machine.
- **Linux version:** the binary needs glibc at least as new as the build image's (2.34). Debian 12 and later are fine; Alpine isn't, because it doesn't use glibc.

## 3. Docker image

You need a running Docker with BuildKit (buildx). Maven and GraalVM come from the build images.

```bash
docker build -f deploy/Dockerfile -t hello-native .
docker run --rm hello-native Jimmy    # Hello, Jimmy!
```

The Dockerfile has two stages:

1. **Build:** runs the same `mvn -Pnative package` as section 1, but on Linux with GraalVM.
2. **Run:** copies only the binary into a small Debian image and runs it as a non-root user. The final image has no JVM or Maven.

The image has the same CPU type as the machine that built it.
