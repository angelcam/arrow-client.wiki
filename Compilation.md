Arrow Client compilation is currently supported for x86, x86\_64 and ARM 
platforms. Other platforms, such as MIPS, should work fine as well. 
Compilation for x86 and x86\_64 can be done directly on a particular 
machine. ARM binaries can be compiled using a cross-compiler or 
directly in the target or in a virtualized environment (e.g. QEMU).

### Direct compilation on x86, x86\_64 or ARM

- Download and install Rust build environment (in case you do not already 
  have one) from https://www.rust-lang.org/install.html. 
- Use the following commands to build the Arrow Client binary:
   
```bash
# to build Arrow Client:
cargo build --release
# to build Arrow Client with network scanning feature:
cargo build --release --features "discovery"
```

- You will find the binary in the `target/release/` subdir.
- Run the application without any arguments to see its usage.

### Cross-compilation

First of all, there are some dependencies. You will need the following:

* cross-compiler with C++ support based on gcc 4.7 or later
* target system based on GNU libc or MUSL (uClibc is not supported)

In case of Raspberry Pi, you can get your cross-compiler from:

https://github.com/raspberrypi/tools

If your toolchain does not meet the requirements, you can always build 
a new one. You can build it on your own or you can use a tool for automated 
toolchain generation such as Buildroot:

https://buildroot.org/

*Note that if you build a new toolchain, you will probably need to 
recompile the rest of your target system as well.*

You will also need some extra libraries:

* OpenSSL 1.0.x or later
* libpcap 1.6 or later (optional)

You can either compile them on your own or use some pre-compiled binaries
that match your target system.

Let's get started! Get your copy of Rust from here:

```bash
git clone https://github.com/rust-lang/rust.git
```

and checkout to the latest stable version, e.g.:

```bash
cd rust
git checkout 1.11.0
```

Add the gcc cross-compiler into the PATH env. variable, e.g.:

```bash
export PATH=~/pi-tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin:$PATH
```

Then build the Rust cross-compiler, e.g.:

```bash
./configure --target=arm-unknown-linux-gnueabihf \
    --release-channel=stable

make && make install
```

If you want to make your binaries smaller, you can disable *jemalloc* and compile
Rust without it, e.g.:

```bash
./configure --target=arm-unknown-linux-gnueabihf \
    --release-channel=stable \
    --disable-jemalloc

make && make install
```

When the Rust cross-compiler is ready, you will have to modify your 
cargo configuration in order to tell the Rust compiler the name of your gcc 
linker for the target architecture. For `arm-unknown-linux-gnueabihf` target, 
insert the following configuration into your `~/.cargo/config`:

```toml
[target.arm-unknown-linux-gnueabihf]
ar     = "arm-linux-gnueabihf-ar"
linker = "arm-linux-gnueabihf-gcc"
```

Finally, set CC env. variable to the path of your gcc cross-compiler, e.g.:

```bash
export CC=~/pi-tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin/arm-linux-gnueabihf-gcc
```

and add libraries for the target architecture into the LD_LIBRARY_PATH env. 
variable, e.g.:

```bash
export LD_LIBRARY_PATH=~/pi-tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/lib:$LD_LIBRARY_PATH
```

Now, you are ready to build the Arrow Client for the target architecture, e.g.:

```bash
# to build Arrow Client:
cargo build --target=arm-unknown-linux-gnueabihf --release
# to build Arrow Client with network scanning feature:
cargo build --target=arm-unknown-linux-gnueabihf --release --features "discovery"
```