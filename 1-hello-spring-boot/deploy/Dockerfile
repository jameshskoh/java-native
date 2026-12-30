# Build from the project folder: docker build -f deploy/Dockerfile -t hello-spring-native .

# Stage 1: GraalVM plus Maven, builds the Linux binary.
FROM ghcr.io/graalvm/native-image-community:25-ol9 AS build
COPY --from=maven:3-eclipse-temurin-25 /usr/share/maven /opt/maven
WORKDIR /build
COPY pom.xml .
COPY src src
# GraalVM targets ARMv8.1 by default; "compatibility" also covers older CPUs such as the Pi 4B's.
ENV NATIVE_IMAGE_OPTIONS=-march=compatibility
RUN --mount=type=cache,target=/root/.m2 /opt/maven/bin/mvn -B -Pnative native:compile

# Stage 2: only the binary. No JVM, no Maven.
FROM debian:12-slim
COPY --from=build /build/target/hello-spring-native /usr/local/bin/hello-spring-native
USER nobody
EXPOSE 8080
ENTRYPOINT ["hello-spring-native"]
