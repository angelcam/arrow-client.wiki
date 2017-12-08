Arrow Client compilation is currently supported on Linux systems for majority 
of x86, x86\_64, ARM and MIPS CPUs. Compilation for x86 and x86\_64 is 
really straightforward and can be done directly on a particular machine. 
ARM and MIPS binaries can be compiled either directly or using a cross-compiler.

_Note that we support only GNU and MUSL C libraries, uClibc is not supported. 
In order to use the Arrow Client on old systems based on uClibc, you can build 
a binary statically linked to MUSL (see below for more info)._

## Direct compilation

1. Install Rust.
2. Install dependencies.
3. Build the Arrow Client.

### Installing Rust

Download and install Rust build environment (in case you do not already have 
one) and make sure it is up to date. Follow the instructions at:

https://www.rust-lang.org/install.html

### Installing dependencies

In order to build the Arrow Client, you need to install a development package
for **OpenSSL** and optionally a development package for **libpcap** (if you
want to use the network scanning feature). The exact method of installing these
packages depends on your Linux distribution. Here you can see examples for
Ubuntu and Fedora:

Ubuntu:
```bash
sudo apt update
sudo apt install libssl-dev libpcap-dev
```

Fedora:
```bash
sudo dnf install openssl-devel libpcap-devel
```

### Building the Arrow Client

Clone this repository:
```bash
git clone https://github.com/angelcam/arrow-client.git arrow-client
```

Enter the directory:
```bash
cd arrow-client
```

And build the Arrow Client. Use the following command to build the Arrow 
Client **without** the network scanning feature:
```bash
cargo build --release
```

or this command to build the Arrow Client **with** the network scanning feature:
```bash
cargo build --release --features discovery
```

You will find the resulting binary in the `target/release/` subdirectory. Run the 
application with no arguments to see its usage.

Optionally, you can strip all the symbols from the binary to make it smaller:

```bash
strip target/release/arrow-client
```

## Cross-compilation

If your target system does not have enough resources to host the whole build 
process or you cannot use direct compilation for some reason, you will need to 
cross-compile the Arrow Client. There are two ways how to cross-compile the 
Arrow Client. You can either build a statically-linked binary or a 
dynamically-linked one.

We recommend building dynamically linked binaries unless your build target is 
not supported by Rust. Follow [this link](https://forge.rust-lang.org/platform-support.html) 
to see the list of all targets supported by Rust. If your target is not supported 
but your CPU is, you can link the Arrow Client statically with MUSL.

For example, let's say we need to build the Arrow Client for the 
`arm-unknown-linux-uclibc` target. The target is quite common for small devices 
with older systems but it is not supported by Rust. Fortunately, there is a 
similar build target - `arm-unknown-linux-musleabi` which is supported. We can use 
this fact and link our binary statically with MUSL. This way, we can build the 
Arrow Client for the `arm-unknown-linux-musleabi` Rust target using our old uClibc 
based toolchain. The resulting binary will have its own C library included and 
there will be no dynamic dependencies.

The same technique can be used for all `arm-unknown-linux-*` and 
`mips(el)-unknown-linux-*` build targets. See the "building a statically-linked 
binary" section below for more info.

### Building a dynamically-linked binary

Please note that **this is the preferred way**. Do not build statically-linked 
binaries unless you have a good reason for doing that.

In order to build the Arrow Client, you will need a cross-compilation toolchain 
for your device and OpenSSL and optionally libpcap libraries for the target 
system (including development files). The libpcap library is only needed if you 
want to build the Arrow Client with the network scanning feature.

Unfortunately, getting the toolchain is very device specific and it is beyond the 
scope of this guide. Similarly, we cannot cover all possible ways of getting 
OpenSSL and libpcap libraries. You can either use libraries shipped with your 
target system or compile your own version.

For simplicity, we will focus here on building the Arrow Client for Raspberry 
Pi. You can modify these steps quite easily for other devices. Please note that 
there is also a detailed [guide](https://github.com/angelcam/arrow-client/wiki/Compilation-for-OpenWrt-and-LEDE) 
focused on building the Arrow Client for OpenWrt and LEDE.

In order to build the Arrow Client for Raspberry Pi, follow these steps:

1. Install Rust.
2. Get a cross-compilation toolchain for Raspberry Pi.
3. Get OpenSSL and libpcap libraries for Raspberry Pi.
4. Build the Arrow Client.

#### Installing Rust

Download and install Rust build environment (in case you do not already have 
one) and make sure it is up to date. Follow the instructions at:

https://www.rust-lang.org/install.html

Once you have Rust installed, add `arm-unknown-linux-gnueabihf` Rust target 
using `rustup`:

```bash
rustup target add arm-unknown-linux-gnueabihf
```

#### Getting a cross-compilation toolchain for Raspberry Pi

You can download a cross-compilation toolchain for Raspberry Pi from here:

https://github.com/raspberrypi/tools

Simply type:

```bash
git clone https://github.com/raspberrypi/tools.git pi-tools
```

and add the toolchain to your `PATH`:

```bash
export PATH=`pwd`/pi-tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin:$PATH
```

#### Getting OpenSSL and libpcap libraries for Raspberry Pi

_work in progress_

#### Building the Arrow Client

Clone this repository:
```bash
git clone https://github.com/angelcam/arrow-client.git arrow-client
```

Enter the directory:
```bash
cd arrow-client
```

Tell `cargo` what is the name of your cross linker and `ar` by adding the
following lines into your `.cargo/config`:

```toml
[target.arm-unknown-linux-gnueabihf]
ar = "arm-linux-gnueabihf-ar"
linker = "arm-linux-gnueabihf-gcc"
```

Tell Rust the name of your cross C compiler for building C dependencies:

```bash
export CC_arm_unknown_linux_gnueabihf=arm-linux-gnueabihf-gcc
```

And finally build the Arrow Client. Use the following command to build the Arrow 
Client **without** the network scanning feature:
```bash
cargo build --release --target arm-unknown-linux-gnueabihf
```

or this command to build the Arrow Client **with** the network scanning feature:
```bash
cargo build --release --features discovery --target arm-unknown-linux-gnueabihf
```

You will find the resulting binary in the `target/arm-unknown-linux-gnueabihf/release/` 
subdirectory. Put the binary into your device along with `libssl.so*`, `libcrypto.so*` 
and `libpcap.so*` (optional) and run the application with no arguments to see its usage.

Optionally, you can strip all the symbols from the binary to make it smaller:

```bash
arm-linux-gnueabihf-strip target/arm-unknown-linux-gnueabihf/release/arrow-client
```

### Building a statically-linked binary

_work in progress_