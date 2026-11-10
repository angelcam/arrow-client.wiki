So you want to start with integration of Arrow Client into your device or you just want to play with it? Good! This is the document you should read. In this little how to, we go briefly through compilation, setting up your environment, application usage and the *pairing procedure*. In the end, you will know what Arrow Client really is and how it works.

## Compilation

To compile the Arrow Client for your device, follow these guides:

* [Compilation](https://github.com/angelcam/arrow-client/wiki/Compilation)
* [Compilation for OpenWrt and LEDE](https://github.com/angelcam/arrow-client/wiki/Compilation-for-OpenWrt-and-LEDE)
* [Optimizations](https://github.com/angelcam/arrow-client/wiki/Optimizations)

Arrow integrators SHOULD also follow this guide:

* [Integration best practices](https://github.com/angelcam/arrow-client/wiki/Integration-best-practices)

## Environment

The application requires `/etc/arrow` directory for storing its configuration file generated on the first start (the path to the configuration file can be changed using a command line argument). The directory must also contain files named `rtsp-paths` and `mjpeg-paths` in case the network scanning feature is enabled. The files should contain RTSP paths and MJPEG paths that will be checked on service discovery. You can use the files from this repository.

```bash
sudo mkdir /etc/arrow
sudo cp rtsp-paths /etc/arrow/rtsp-paths
sudo cp mjpeg-paths /etc/arrow/mjpeg-paths
```

## Application usage

First of all, you will need an RTSP server with an H.264 or H.265 video stream and RTP over TCP support. Alternatively, you can also use an HTTP server with an MJPEG stream. Let us suppose the stream is accessible at:

```text
rtsp://localhost/webcam.264
```

Our Arrow Servers are accessible at:

```text
arr-rs.angelcam.com:8900
```

This is the address your client should connect to. You will also need a CA certificate to verify server's identity. You can find Angelcam root certificates in the root of this repository. The application requires root privileges in order to access your network interfaces. All logs can be found in your syslog. Assuming you are logged-in as root and the `arrow-client` is in your `PATH`, you can use a command like this:

```bash
arrow-client arr-rs.angelcam.com:8900 \
    -c root-g2.pem \
    -R "rtsp://localhost/webcam.264"
```

For more options, start the application without any arguments.

## Pairing procedure

Assuming you have your client running and it knows about at least one IP camera with an H.264 or H.265 stream over RTSP, or an MJPEG stream, you can proceed to the pairing procedure. This procedure is designed to verify you as an owner of the Arrow Client and it lets you add the IP camera under your Angelcam account. In case the network scanning is enabled, you can add all IP cameras visible to the client under your Angelcam account. For security reasons, it is possible to initiate the pairing procedure only within the first 20 minutes after the application is started, so it is a good idea to restart the client first.

You can pair the device in three ways. They are listed from the most recommended one:

1. [Enter the UUID of the client](#option-1-enter-the-uuid) (recommended).
2. [Open the direct pairing link](#option-2-open-the-direct-pairing-link) with the UUID already filled in.
3. [Enter the MAC address and verify it with a QR code](#option-3-mac-address-and-qr-code-least-recommended) (least recommended).

### Finding the UUID

The UUID is a unique identifier the client generates on its first start and stores in its configuration file. By default, the configuration file is located in `/etc/arrow/config.json` (or wherever the `--config-file` option points). To print the UUID, run:

```bash
sudo grep -oE '"uuid" *: *"[0-9a-f-]+"' /etc/arrow/config.json
```

The client must have been started at least once for the file to exist.

### Option 1: Enter the UUID

Go to [my.angelcam.com/connect/diy-angelbox](https://my.angelcam.com/connect/diy-angelbox/) and enter the UUID of the client. In case the IP camera is password protected, you will see a form allowing you to enter the credentials. Then select the streams you want to add under your Angelcam account. No QR code step is needed, because knowing the UUID already proves that you have access to the device.

### Option 2: Open the direct pairing link

Put the UUID into the following URL and open it in your web browser:

```
https://my.angelcam.com/connect/angelcam-ready-direct/{UUID}/
```

The rest of the procedure is the same as in option 1. If you are integrating the client into your own device, consider adding this link to the web admin of the device, see [Integration best practices](https://github.com/angelcam/arrow-client/wiki/Integration-best-practices#11-use-the-so-called-direct-pairing-method).

### Option 3: MAC address and QR code (least recommended)

_**Note:** This is the least recommended way of pairing. Use it only when you cannot get the UUID of the client. Because a MAC address is printed on the device and can be guessed, this method has to verify that you are the owner by showing a QR code to the camera. **You need a working camera that is able to see and read the QR code on your screen.** Without it, the pairing cannot be completed._

Go to [my.angelcam.com/connect/diy-angelbox-mac](https://my.angelcam.com/connect/diy-angelbox-mac/) and enter MAC address of the device running the Arrow Client (the client uses MAC address of the first configured ethernet/wlan interface):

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
