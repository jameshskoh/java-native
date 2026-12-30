# Building and deploying hello-spring-native

Run every command from the project folder (the one with `pom.xml`).

## 1. Run on the JVM (daily development)

Needs Maven and JDK 25 or later.

```bash
mvn spring-boot:run
curl localhost:8080    # Hello world!
```

## 2. Check the AOT step on the JVM (fast, no native compile)

```bash
mvn -Pnative clean package
java -Dspring.aot.enabled=true -jar target/hello-spring-native-1.0.0.jar
```

If this fails, fix it before spending minutes on a native build. If it works, missing reflection hints are still possible.

## 3. Native binary for this machine

Needs `GRAALVM_HOME` pointing at GraalVM 25 or later, and a C toolchain, as in `0-hello-world`.

```bash
mvn -Pnative native:compile
./target/hello-spring-native
```

`mvn -Pnative package` on its own does not build a binary here. It stops after the AOT step.

## 4. Docker image

The native build peaks at about 4.5 GB, so 6 GB for Docker is enough for this app. Spring's docs recommend 8 GB, which larger apps may need. With Colima:

```bash
colima start --cpu 4 --memory 6
```

```bash
docker build -f deploy/Dockerfile -t hello-spring-native .
docker run --rm -p 8080:8080 --memory=160m hello-spring-native -Xmx64m
curl localhost:8080    # Hello world!
```

`-Xmx64m` caps the heap. With these limits the container used about 26 MB after 1,000 sequential requests; a real app will need more.

The image has the same CPU type as the machine that built it.
