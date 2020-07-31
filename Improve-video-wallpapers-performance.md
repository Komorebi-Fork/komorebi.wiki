Playing videos is a demanding task to any CPU/GPU. To have a video as a wallpaper, it's important that it causes minimal impact on your setup. Here are some tips you can follow if Komorebi is using too many system resources.

## Ensure hardware decoding is working

Komorebi uses GStreamer for video decoding; this means that, if supported, GStreamer will automatically use your GPU for hardware-accelerated decoding, which can provide a big boost to performance.

You can check for hardware-decoding capabilities by trying to run an instance of mpv with `-hwdec` enabled:

```bash
mpv -hwdec myVideo.mp4
```

If this command outputs lines similar to:

```
libva info: VA-API version 0.39.4
libva info: va_getDriverName() returns 0
libva info: Trying to open /usr/lib/x86_64-linux-gnu/dri/i965_drv_video.so
libva info: Found init function __vaDriverInit_0_39
libva info: va_openDriver() returns 0
AO: [alsa] 48000Hz stereo 2ch float
Using hardware decoding (vaapi).
VO: [opengl] 1920x816 vaapi
```

Then it means hardware decoding is working.

You can also run `vainfo` to check for driver support.

If you're using Intel CPU/GPU, running `intel_gpu_top` shows the current workload on your system; if, while running Komorebi, you see some usage on `Video/0`, then it's working.

If none of the above works, you might simply not have your system setup properly for hardware-decoding. This varies from distro to distro, so you'll have to search it up for some pages.

The [Hardware video acceleration](https://wiki.archlinux.org/index.php/Hardware_video_acceleration) page from the Arch wiki contains very useful information that can be applied to any setup.

## Re-encode your video using a tool

Re-encoding your video can help reduce overall CPU usage as well. For that, you can use [HandBrake](https://handbrake.fr/), an open-source video transcoder. Simply select a General preset, such as the _Very Fast 1080p30_ preset, and re-encode your video.

In an Intel i5-8250u CPU and with [COSTA RICA 4K Video](https://www.youtube.com/watch\?v\=LXb3EKWsInQ), re-enconding the video to 1080p reduced CPU usage from 18% to 11%.

## Use Komorebi's performance settings

Komorebi comes with performance options you can tweak to your setup:

- **Pause Video playback on un-focus** stops video processing when you focus on any other window; depending on your setup, this can be immensely helpful without you even noticing the video pausing
- _more options coming soon_

