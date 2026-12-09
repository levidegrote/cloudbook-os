# Real ChromiumOS remote desktop

Cloudbook's remote mode is a client for a separately hosted virtual machine, not a simulation. It is not the commercial Google ChromeOS distribution. The prebuilt ChromiumOS developer/test image runs Chromium; consumer Google services and ChromeOS-only features are not guaranteed. Do not use test images for sensitive accounts.

## 1. Prepare a host

Use a private x86-64 Linux server or personal Linux machine with working KVM (/dev/kvm), 4 virtual CPUs, and about 16 GiB available to the guest. If hosted in a VM, the provider must support nested virtualization. Hosting may cost money. No cloud resources are provisioned by this project.

Install QEMU and obtain a current public ChromiumOS VM image using the [official prebuilt VM guide](https://www.chromium.org/chromium-os/developer-library/guides/containers/prebuilt-vm-guide/). Follow its download and extraction steps. Pick a current supported image; the example version in the guide is not necessarily current.

## 2. Start the VM privately

Follow the official QEMU launch command, but replace the graphical display option with these QEMU options:

    -display none -vnc 127.0.0.1:0

If using the guide's guest SSH port forwarding, bind it to loopback only:

    -netdev user,id=user0,hostfwd=tcp:127.0.0.1:2222-:22

Do not enable remote debugging or expose test-image SSH, VNC, or debug ports publicly. Use a disposable testing session if supported by the image. Keep the guest and host updated.

## 3. Serve noVNC

Install noVNC and websockify from your distribution or their official repositories. For a local smoke test, run the noVNC proxy on loopback, targeting the QEMU VNC socket:

    ./utils/novnc_proxy --listen 127.0.0.1:6080 --vnc 127.0.0.1:5900

Use SSH local forwarding from a trusted administrator workstation to test:

    ssh -L 6080:127.0.0.1:6080 user@your-host

Then visit http://localhost:6080/vnc.html on that workstation.

For the public GitHub Pages client, configure a TLS reverse proxy for the noVNC HTML and WebSocket path, with private access control protecting BOTH the page and WebSocket handshake. Prefer a private VPN or a properly authenticated gateway that supports embedding. Restrict allowed origins and framing to the exact Cloudbook site origin, https://levidegrote.github.io, and keep all raw VNC and websockify listeners private. Test authentication, authorization, and WebSocket origin checks before exposing anything. If your authentication provider refuses cross-site framing or third-party cookies, use a compatible secure gateway; do not remove authentication to make embedding work.

See [noVNC deployment documentation](https://novnc.com/noVNC/docs/EMBEDDING.html). A server URL alone does not prove a successful connection.

## 4. Connect

Open https://levidegrote.github.io/cloudbook-os/?remote=1 and enter the private HTTPS noVNC page URL (without tokens or passwords). Use the viewer to interact with the VM. The hover ChatGPT sidebar is available in the surrounding page; its optional AI backend is independent of the VM.

The existing web demo remains at the normal site URL. No VM, HTTPS endpoint or end-to-end remote connection has been provisioned or tested by this repository.
