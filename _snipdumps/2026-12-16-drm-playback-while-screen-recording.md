---
layout: snipdump
title: "Avoid black screens playing Netflix on macOS while a screen recorder is running"
date: 2026-12-16
tags: [macos, chrome, edge, drm, widevine, netflix, browser]
categories: [code]
language: shell
---

## The problem

Open Netflix (or Disney+, Prime Video, ...) while a screen-recording or "monitoring" tool is running and you often get a **black video** or a playback error. Company-managed laptops with a behaviour-analysis or screen-capture agent are the classic case: the agent captures the screen, the DRM sees a capture session and refuses to hand over a clean picture.

This is not a bug. It's the DRM's *output protection*: hardware-accelerated video is composited on a path that capture APIs can't read. The trick below doesn't touch the encryption or the licence exchange. It only makes the browser **composite video in software**, so it behaves like any other window on screen.

> **Warning**
> Read this before using it on a work device:
> - It does **not** hide anything. Once the video is composited in software, the recorder can see exactly what you're watching, so your viewing becomes visible to whoever reads those recordings.
> - Company policy may forbid streaming on a managed device, with or without a recorder. Check first.
> - This is for playing content you have a subscription for. It is not a way to save or redistribute it, and your streaming provider's terms still apply.
{: .admonition .warning }

## The idea: a separate browser, without GPU acceleration

You don't want to turn off hardware acceleration in your everyday browser, because that makes everything else slower. Instead, run a **second, isolated instance** of the same browser with its own profile and GPU acceleration switched off.

- `--user-data-dir` gives the instance its own profile folder, so it runs next to your normal browser instead of attaching to it. Without it, the flag below is silently ignored because the running browser handles the request.
- `--disable-gpu` turns off GPU compositing for that instance.

## Launch it from Terminal

{% highlight shell linenos %}
open -na "Google Chrome" --args \
  --user-data-dir="$HOME/Library/Application Support/Google/Chrome-Netflix" \
  --disable-gpu \
  https://www.netflix.com
{% endhighlight %}

For Microsoft Edge, swap the app name and the profile folder:

{% highlight shell linenos %}
open -na "Microsoft Edge" --args \
  --user-data-dir="$HOME/Library/Application Support/Microsoft Edge/Edge-Netflix" \
  --disable-gpu \
  https://www.netflix.com
{% endhighlight %}

`open -n` forces a **new** instance even if the browser is already running. The profile folder is created on first launch. Log in to Netflix once; it stays logged in for this profile.

## Make it permanent: install the site as an app

Launching from Terminal every time gets old. Install the site as an app from that isolated instance:

- **Chrome**: ⋮ → **Cast, save, and share** → **Install page as app**
- **Edge**: ⋯ → **Apps** → **Install this site as an app**

You now get a Netflix icon in your Dock and Launchpad. Launching the app afterwards is enough; you don't need to run the command with the flag again.

## Trade-offs

- **Quality is capped.** Chrome and Edge on macOS play Netflix at up to 720p anyway, since they use the software-based Widevine L3. Don't expect 1080p or 4K here; Safari is the only macOS browser that gets more.
- **Higher CPU use and battery drain.** Software compositing and decoding is more work for the CPU. Fine for a TV episode on a laptop with the charger plugged in, less great on battery.
- **It can stop working.** It relies on how the browser and the DRM interact today. A browser or Widevine update, or a stricter recorder, may change the behaviour.
- **Some capture tools still win.** If an agent blocks playback by detecting the recorder itself rather than by receiving black frames, this doesn't help.

## Clean up

To remove the setup, delete the installed app and the profile folder:

{% highlight shell linenos %}
rm -rf "$HOME/Library/Application Support/Google/Chrome-Netflix"
rm -rf "$HOME/Library/Application Support/Microsoft Edge/Edge-Netflix"
{% endhighlight %}
