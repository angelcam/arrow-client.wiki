Arrow Client compilation is currently supported for x86, x86\_64 and ARM 
platforms. Compilation for x86 and x86\_64 can be done directly on 
a particular machine. ARM binaries can be compiled using a cross-compiler or 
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

First of all, you will need gcc cross-compiler. In case of ARM, you can 
download it from https://github.com/raspberrypi/tools. You will also have to 
add some essential libraries for the target architecture (e.g. OpenSSL).

Now, you need to get your copy of Rust:

```bash
git clone https://github.com/rust-lang/rust.git
```

Add the gcc cross-compiler into the PATH env. variable, e.g.:

```bash
export PATH=~/pi-tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin:$PATH
```

Then build the Rust cross-compiler, e.g.:

```bash
./configure --target=arm-unknown-linux-gnueabihf && make && make install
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