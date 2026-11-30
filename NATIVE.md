# What native code adds

Projects with JNI or other native code (netty, netty-tcnative, lz4-java, zstd-jni, snappy-java,
jna, jffi, async-profiler, the Corretto crypto provider) need more than the Java workflows give.

1. One build job per target platform, on a native runner: `ubuntu-24.04` for linux x86_64 and
   `ubuntu-24.04-arm` for linux aarch64. Both are free on public repositories. No cross compiler
   unless upstream's own build uses one.
2. The C toolchain is part of the build input. Pin the container image by digest or record the
   runner image version, and write compiler, CMake, Go and Perl versions into the SBOM as tools.
3. Never reuse a prebuilt native binary from the upstream git tree (jna and jffi commit them).
   Delete them in the prepare step and fail if the build output contains one that was not built.
4. Record the C library per output: `glibc` or `musl` and the oldest glibc symbol version the
   library needs (`objdump -T <lib> | grep -o 'GLIBC_[0-9.]*' | sort -V | tail -1`). That minimum
   goes into the SBOM and the per dependency page.
5. Vendored C sources (git submodules such as lz4 and BoringSSL) are components in the SBOM with
   their commit SHA, URL and licence. The Maven and Gradle SBOM plugins do not see them.
6. The Java jar that bundles the natives is assembled in a last job from the per platform outputs,
   then compared and signed like any other output.
7. Test on each target distribution and C library the consumer supports, in containers, with the
   upstream test suite. This runs when a consumer reports a platform problem, not on every build.
