# Subtitle Edit for Unraid (NVIDIA, VNC, and browser UI)

The published image includes Subtitle Edit `v5.5.0-rc5`, its Linux runtime
dependencies, the OpenJDK 21 headless Java runtime, and the jlesage browser
desktop with VNC and browser audio. The `java` command is available to plugins
and other tools that need a Java runtime; `libXtst` is included for Java
plugins that load AWT native libraries such as LanguageTool.
GitHub Actions builds and publishes it to GitHub Container Registry whenever
the `main` branch changes.

## Install on Unraid

Use the Unraid template at `unraid-template.xml`, or pull the prebuilt image:

```bash
docker pull ghcr.io/madsmap-beep/subtitle_edit_unraid_nvidia:5.5.0-rc5
```

No local Docker build is required.

## Run manually

```bash
docker run -d \
  --name=SubtitleEdit \
  --gpus=all \
  -p 3001:5800 \
  -p 5900:5900 \
  -e USER_ID=99 \
  -e GROUP_ID=100 \
  -e NVIDIA_VISIBLE_DEVICES=all \
  -e NVIDIA_DRIVER_CAPABILITIES=all \
  -e WEB_AUDIO=1 \
  -e VNC_PASSWORD='edit1234' \
  -v /mnt/user/appdata/subtitleedit:/config \
  -v /mnt/user/media:/data \
  --restart unless-stopped \
  ghcr.io/madsmap-beep/subtitle_edit_unraid_nvidia:5.5.0-rc5
```

Open `http://UNRAID-IP:3001/` for the browser desktop and audio.
Traditional VNC clients can connect to `UNRAID-IP:5900`.
Browser audio is streamed through the web UI on port 3001; **no extra audio
port is needed**. Raw VNC clients do not carry audio.

## Language and keyboard support

The image includes UTF-8 locale data for all locales and XKB keyboard layouts.
`LANG` controls the application locale; `KEYBOARD_LAYOUT` controls the desktop
keyboard map. For Portuguese (Portugal), set both to:

```text
LANG=pt_PT.UTF-8
KEYBOARD_LAYOUT=pt
```

In Unraid, configure these in the container's variables. For `docker run`, add
`-e LANG=pt_PT.UTF-8 -e KEYBOARD_LAYOUT=pt`. Other XKB layouts can be selected
with `KEYBOARD_LAYOUT` (for example, `us` or `fr`).

`VNC_PASSWORD` is optional. If omitted or empty, VNC works without a password.
VNC passwords are limited to eight characters. The browser interface is
unauthenticated by default; expose it only to trusted networks or use a trusted
HTTPS reverse proxy.

## Unraid media permissions

The Unraid template defaults `USER_ID=99` and `GROUP_ID=100` (`nobody:users`),
matching standard Unraid share ownership. If the media files have different
ownership, override both values in the template's advanced settings to match
the owner and group that have write access. Recreate the container after
changing IDs. A read/write Docker mapping alone does not override host
filesystem permissions.

## Linux file picker sorting

The image now starts a D-Bus session and prefers the GTK desktop portal, matching the sortable native chooser used by gMKVExtractGUI. Sorting has been confirmed working. The existing jlesage base already provides both noVNC and direct VNC, so changing VNC implementations is not necessary.

## Unraid template

Copy `unraid-template.xml` to
`/boot/config/plugins/dockerMan/templates-user/my-SubtitleEdit.xml` on Unraid,
then add it from the Docker tab's **Add Container** → **Template** menu. The
template maps the browser UI, optional direct VNC, `/config`, and `/data`.

The host must have a working NVIDIA driver and NVIDIA Container Toolkit/runtime
configured for Docker. The image sets NVIDIA device/capability variables and
`--gpus=all` requests GPU access. Older Unraid NVIDIA runtimes may need
`--runtime=nvidia` instead. GPU access does not mean every Subtitle Edit
operation is GPU-accelerated; the virtual desktop uses Xvfb for UI rendering.

## Published image

GitHub Actions publishes `latest` and `5.5.0-rc5` tags to
`ghcr.io/madsmap-beep/subtitle_edit_unraid_nvidia`. If the package is private,
make it public in the repository's **Packages** → **Package settings**.

## Vulkan GPU acceleration

The image includes the Vulkan loader, Mesa Vulkan drivers (including Mesa drivers for supported AMD and Intel GPUs), and `vulkaninfo`. Whisper.cpp GPU acceleration depends on Subtitle Edit's downloaded Linux binary, your GPU, and the host drivers; it is not guaranteed on every device. The Linux UI may still label the Whisper.cpp option as CPU even when its Linux binary supports Vulkan.

- **AMD/Intel:** install the appropriate host kernel drivers and add the optional `/dev/dri` device mapping in the Unraid container template. The host GPU and render node must be accessible to the container user. If Vulkan reports permission errors, check the host ownership and permissions of `/dev/dri/renderD*` and `/dev/dri/card*`; do not assume fixed group IDs.
- **NVIDIA:** install/configure the NVIDIA Container Toolkit on Unraid and expose the GPU with `--gpus=all`. The template already sets `NVIDIA_VISIBLE_DEVICES=all` and `NVIDIA_DRIVER_CAPABILITIES=all`; the host runtime must provide a compatible NVIDIA Vulkan driver/ICD. Mesa does not replace NVIDIA's proprietary Vulkan driver.

To diagnose device visibility, run `vulkaninfo --summary` inside the container. A working Vulkan loader alone does not mean a GPU is available; the output should list the intended physical device. Vulkan support here is separate from NVIDIA-only cuBLAS and Windows-only Whisper Const-me.
