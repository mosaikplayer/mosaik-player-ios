---
title: Open-Source Components
---

# Open-Source Components

Mosaik plays video with open-source software. The app lists these components and their full license texts under Settings › Open Source Licenses.

| Component | Version | License | Upstream source | Changed for Mosaik |
| --- | --- | --- | --- | --- |
| AetherEngine | 7.53.1 | LGPL-3.0 with Apple Store / DRM Exception | [superuser404notfound/AetherEngine](https://github.com/superuser404notfound/AetherEngine/tree/0839aeee18dd0818c5c307a3c5ecba8ea3161b22) | Yes |
| FFmpegBuild | 3.11.1 | LGPL-2.1-or-later | [superuser404notfound/FFmpegBuild](https://github.com/superuser404notfound/FFmpegBuild/tree/6b5d084664234649c258248d16111dbac64684be) | Yes |
| FFmpeg | 8.1.3 | LGPL-2.1-or-later | [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg/tree/1041abdc962f4cc4f394aa8de9dc5236c0c3b9e7) | Yes |
| dav1d | 1.5.4 | BSD-2-Clause | [videolan/dav1d](https://github.com/videolan/dav1d/tree/54706fc6bc0cdecab7e9593974a4039cc038fca7) | No |
| zimg | 3.0.6 | WTFPL | [sekrit-twc/zimg](https://github.com/sekrit-twc/zimg/tree/f819b14e8f39d1282400b0d9543e8ef73c1b2bbd) | No |
| libzvbi | 0.2.46 | LGPL-2.1-or-later / MIT | [zapping-vbi/zvbi](https://github.com/zapping-vbi/zvbi/tree/34bb6f660c5c1bacd4a66cc7b22311e4ca3c1ab5) | Yes |
| LibDovi | 2.1.0 | MIT | [superuser404notfound/LibDovi](https://github.com/superuser404notfound/LibDovi/tree/0d7cce1d6836a30d13a3a2326e50a153af53f014) | Yes |
| libdovi / dolby_vision | 3.4.0 | MIT | [quietvoid/dovi_tool](https://github.com/quietvoid/dovi_tool/tree/d1abe0e27ff2c7ab3339614d06db9f8a058af6b2) | No |
| LibTrueHD | 3.1.0 | MIT / Apache-2.0 | [superuser404notfound/LibTrueHD](https://github.com/superuser404notfound/LibTrueHD/tree/73bee84d7ac7b8619db570e36490b92761fe91a6) | Yes |
| Rust runtime | 1.98.1 | MIT / Apache-2.0 with LLVM exception / Unicode-3.0 | [rust-lang/rust](https://github.com/rust-lang/rust/tree/48a229ceaefd4985c50990b14116b6d856af0985) | No |

FFmpeg is built without GPL, non-free or version-3 parts and is shipped as separate dynamic libraries.

## Source code as used in Mosaik

For each Mosaik build, the source of these components exactly as built into the app, including Mosaik's changes, the build scripts and the license texts, is published as a download under [Releases](https://github.com/mosaikplayer/mosaik-player-ios/releases).

| Mosaik build | Source archive | SHA-256 |
| --- | --- | --- |
| 1.0 (1) | [mosaik-source-1.0-1.tar.gz](https://github.com/mosaikplayer/mosaik-player-ios/releases/tag/source-1.0-1) | `1e2919dbefe8fa83da602012763795f991d93b4f163614090764f7f9985ea49b` |

Each archive contains build instructions in `README-SOURCE.txt`. If the archive for your build is missing, write to [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org).

The table shows the components of the current build; each source archive carries the list for its own build.

---

[Impressum]({{ "/impressum/" | relative_url }}) · [Datenschutz / Privacy]({{ "/privacy/" | relative_url }})
