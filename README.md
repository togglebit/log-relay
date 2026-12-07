# Log-Relay for Kvaser Edge

## Dashboard overview

![Log-Relay dashboard showing recording status, device time, LED indicators, disk usage, logfile conversion and upload counters, CAN bus status, and network connections.](assets/log-relay.png)

*Illustrative dashboard screenshot supplied by the Kvaser Americas team.*

**Kvaser Americas · Example application · 0.4.3 beta · Development build**

Use Log-Relay to collect CAN traffic from a vehicle, machine, or test bench and get the recordings back to your team. The Kvaser Edge records traffic and converts completed logs on the device, then uploads the files to your chosen destination, such as an SFTP server or Dropbox, when it can connect.

[![Download Log-Relay 0.4.3 beta](assets/download-log-relay.svg)](https://github.com/Kvaser-Americas/log-relay/releases/download/v0.4.3-beta/log-relay-0.4.3-beta.zip)

**Download the beta container bundle**, then extract the ZIP on your computer. The download is approximately 624 MB.

[Watch how to load Log-Relay on Kvaser Edge (YouTube)](https://www.youtube.com/watch?v=pbTCsE77sX0)

> **Example software — provided as-is**
>
> This application is provided **as-is, as an example**, without warranty or guaranteed technical support, updates, or bug fixes. You are responsible for evaluation, installation, configuration, testing, maintenance, and determining suitability for your use. Back up device configuration and logs before installation.

## Using Log-Relay

1. **Open the dashboard.** After installing the container, connect your computer directly to the Edge configuration Ethernet port. Put your computer on the same subnet, for example `192.168.10.10/24`, then open <http://192.168.10.100:8080/> and set an admin password on first use.
2. **Set up the CAN bus.** Connect the Edge to your CAN network. In the dashboard, enable the channels you want to record and match each channel's bitrate to its bus.
3. **Choose where to send the files.** Open **Logger → File Upload → Cloud Connection**, choose a destination, and enter its connection details. Test the connection before recording.
4. **Record a short test.** Start recording with traffic on the CAN bus. Check **Overview** for the recording status and active file, then stop recording to close the test log. The Edge converts the completed log locally and queues it for upload.
5. **Check delivery.** Use **Logfile Upload** to see whether the file is waiting for conversion, queued for relay, or uploaded. Open the destination and confirm the file arrived.

If the network drops during a recording, the Edge keeps logging locally. Completed files wait on the device until it can reach the file destination. Check the **Disk** panel during longer runs or extended outages.

## File delivery, VPN, and fleet monitoring

| Feature | What you can do in 0.4.3 beta |
| --- | --- |
| **SFTP file upload** | Send completed CAN log files to a server and folder you control. Enter the host, port, username, and remote folder. Use password or SSH key authentication, and check the server fingerprint when prompted. |
| **Dropbox file upload** | Send completed CAN log files directly to Dropbox. Choose **Dropbox** in **Cloud Connection** and provide the Dropbox authorization token. |
| **VPN access** | In **VPN → Settings**, choose **WireGuard** or **Tailscale** to connect the Edge to a private network. For example, use the tunnel to reach an SFTP server that is only accessible on that network. |
| **ThingsBoard fleet monitoring** | In **Fleet Management**, select **ThingsBoard** and enter the server details and device access token. Monitor device telemetry such as network status, GPS when available, and log-file events such as upload completion. The CAN recordings themselves go to the configured file destination. |

## Live CAN access with CanKing Remote

Use **CanKing Remote** mode to access the Edge unit's live CAN channels over the network from CanKing 7.6 on your computer.

1. Stop any active recording. In the Edge dashboard, open **Mode**. If prompted, click **Install CanKing** to install CanKing Service. The Edge needs internet access for this step.
2. Under **Operating Mode**, select **CanKing Remote** as the current mode and click **Switch Now**.
3. In the **Mode** tab, set a **Service API Key** and confirm the listening port (default `36701`). Generate and download the TLS certificate (`.pem`). On Windows, place it in `C:\ProgramData\Kvaser\CanKing\ca-certificates` on the PC running CanKing.
4. In CanKing, add a remote connection using the Edge hostname or IP address and listening port. Use the service API key as the connection password.

On-device recording is available in **Logger** mode. Switch back to **Logger** on the **Mode** tab before starting another recording.

[Kvaser CanKing Remote guide](https://kvaser.com/developer-blog/kvaser-canking-remote-access-can-buses-over-the-network/)

## What is included

- `rootfs.tar.xz`: prebuilt Debian arm64 container image containing the application.
- `meta.tar.xz`: container metadata.
- `container-config.yaml`: default configuration, matching the supplied WL400S variant.
- Hardware-specific configurations for **WL400S**, **WL420S**, and **WL830S**.
- `_create_WL400S.bat`, `_create_WL420S.bat`, and `_create_WL830S.bat`: Windows helpers that copy the corresponding hardware configuration to `container-config.yaml`.
- `host-config.yaml`: selects the **LinuxCAN** host driver for this image.
- Application `LICENSE` and `NOTICE`, installation notes, and SHA-256 checksums.

## Requirements

- A Kvaser Edge unit matching one of the supplied hardware configuration variants; actual compatibility must be verified on your device.
- Suitable power, USB connection for onboarding, and a computer able to copy files to USB mass storage.
- A direct Ethernet connection for administration, with your computer on the device configuration subnet.
- A compatible Kvaser Edge OS installation.
- For uploads, a network connection to your file destination and credentials that allow the Edge to write files.

---

**Kvaser Americas** · [Kvaser website](https://kvaser.com) · [Kvaser Americas on GitHub](https://github.com/Kvaser-Americas)
