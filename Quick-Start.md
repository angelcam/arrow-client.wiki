So you want to start with integration of Arrow Client into your device or you just want to play with it? Good! This is the document you should read. In this little how to, we go briefly through compilation, setting up your environment, application usage and the *pairing procedure*. In the end, you will know what Arrow Client really is and how it works.

## Compilation

In order to make it simple, we will go only through direct compilation here. If you need to set up a cross-compiler, take a look at this [page](https://github.com/angelcam/arrow-client/wiki/Compilation). Now, let's get started! Arrow Client should be able to run in any Linux environment. Currently, it is tested on Linux x86, x86\_64 and ARM architectures. It is written mostly in Rust and there is also a small part written in C. So first of all, you will need a copy of Rust compiler and gcc. Installation is pretty simple, you can get your copy of Rust compiler here:

https://www.rust-lang.org/downloads.html

In case of gcc, it is enough to install the package provided with your distribution. For a Debian-based distribution, run:

```bash
sudo apt-get install gcc
```

Fedora users will need to use this command:

```bash
sudo dnf install gcc
```

Assuming you have gcc and the Rust compiler installed, you will also need to install some dependencies. Arrow Client has several dependencies but don't worry, you will have to install only one. The others are downloaded automatically. Depending on your distribution, you will have to install OpenSSL development files. In case of Ubuntu, Debian, Raspbian and possibly other Debian-based distributions, you will need a package called `libssl-dev`:

```bash
sudo apt-get install libssl-dev
```

In case of Fedora, the package name is `openssl-devel`:

```bash
sudo dnf install openssl-devel
```

This is it! We have everything we need to compile Arrow Client. We just need to clone this repository and compile the client:

```bash
git clone https://github.com/angelcam/arrow-client.git arrow-client
cd arrow-client
cargo build
```

The resulting binary is called `arrow-client` and you will find it in the `target/debug/` sub-directory.

### Network scanning

The network scanning feature is disabled by default. Enabling it makes the device a gateway for other IP cameras in the same local network. The device will be able to scan the local network for any RTSP services, MJPEG services and HTTP services of the corresponding devices. You will be allowed to add the services/cameras under your Angelcam account. If you want to use the feature, you will have to install one more dependency and re-compile the client. Users of Debian-based distributions can use this command:

```bash
sudo apt-get install libpcap-dev
```

Fedora users will use:

```bash
sudo dnf install libpcap-devel
```

The compilation command changes to:

```bash
cargo build --features "discovery"
```

## Environment

Arrow Client requires access to `/etc/arrow` directory to store its configuration and it also needs files containing RTSP and MJPEG paths in case the network scanning is enabled. The paths must be in `/etc/arrow/rtsp-paths` and `/etc/arrow/mjpeg-paths`. You can use the files from this repository.

```bash
sudo mkdir /etc/arrow
sudo cp rtsp-paths /etc/arrow/rtsp-paths
sudo cp mjpeg-paths /etc/arrow/mjpeg-paths
```

## Application usage

First of all, you will need an RTSP server with H.264 video stream and RTP over TCP support. Let us suppose the stream is accessible at:

```text
rtsp://localhost/webcam.264
```

Our Arrow Servers are accessible at:

```text
arr-rs.angelcam.com:8900
```

This is the address your client should connect to. You will also need a CA certificate to verify server's identity. Currently, we use a self signed certificate. You can find it in this repository. The certificate will be later replaced by a proper EV certificate, so you should also tell the client where it can find the CA certificates in your system. The application requires root privileges in order to access your network interfaces. All logs can be found in your syslog. Assuming you are logged-in as root and the `arrow-client` is in your `PATH`, you can use a command like this:

```bash
arrow-client arr-rs.angelcam.com:8900 \
    -c /usr/share/ca-certificates \
    -c ca.pem \
    -r "rtsp://localhost/webcam.264"
```

For more options, start the application without any arguments.

## Pairing procedure

Assuming you have your client running and it knows about at least one IP camera with an RTSP server and an H.264 stream, you can proceed to the pairing procedure. This procedure is designed to verify you as an owner of the Arrow Client and it lets you add the IP camera under your Angelcam account. In case the network scanning is enabled, you can add all IP cameras visible to the client under your Angelcam account. For security reasons, it is possible to initiate the pairing procedure only within the first 20 minutes after the application is started, so it is a good idea to restart the client first. **If you want to just try the pairing procedure, make sure you are not logged in, otherwise the pairing procedure is permanent and you will not be able to pair the same device again.**

When you are ready, go to [this](https://www.angelcam.com/arrow) web page and enter MAC address of the device running the Arrow Client (the client uses MAC address of the first configured ethernet/wlan interface):

___
![Entering MAC address](https://raw.githubusercontent.com/wiki/angelcam/arrow-client/arrow-pairing-mac.png)
___

In case the IP camera is password protected, you will see a form allowing you to enter the credentials.

___
![Entering credentials](https://raw.githubusercontent.com/wiki/angelcam/arrow-client/arrow-pairing-credentials.png)
___

After entering them, you should be able to see the stream from the camera. Proceed by clicking on the checkbox under the stream.

___
![Preview stream](https://raw.githubusercontent.com/wiki/angelcam/arrow-client/arrow-pairing-checkbox.png)
___

A pop-up window with QR code and the video stream on its right will appear.

___
![QR code pop-up](https://raw.githubusercontent.com/wiki/angelcam/arrow-client/arrow-pairing-qr-code.png)
___

Point the camera to the QR code and wait until it shows "success". The video might be delayed a little bit. If everything goes right, you will be able to add the camera under your Angelcam account.