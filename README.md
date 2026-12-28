# F50 / MU300 firmware — automated ImmortalWrt + mainline kernel build

Builds the ZTE F50 (hardware MU300, Unisoc UMS9620/T760) firmware in GitHub Actions:
an **ImmortalWrt** root filesystem plus mainline **kernel bundles**, and publishes the
finished set as a release. It runs whenever something it depends on moves — a new
ImmortalWrt release, a new kernel.org point release, a new commit on the upstream port —
and can be started by hand at any time.

This repository contains **only the build**: no phone home, no device access, no flashing.

Every file in this repository, and everything a build produces, is described in
[FILES.md](FILES.md).

## zrxk fork customization

This is a fork of [PwnKY/f50-immortalwrt-ci](https://github.com/PwnKY/f50-immortalwrt-ci)
for personal use. It adds:

- the proxy/utility stack described below (passwall, passwall2, ssr-plus, honk, quickfile,
  nikki and adguardhome, with their Chinese translation packages where available);
- the default Argon login background: `assets/argon-bg1.webp` is installed as
  `/www/luci-static/argon/img/bg1.webp` and the theme's `sysauth.ut` is patched to reference
  `img/bg1.webp`;
- a few mainline kernel options required by those packages (see below).

The output verifier checks the packages, the Argon background digest and the login template
reference. Everything else (ImmortalWrt base, mainline kernels, port overlays, Argon/Aurora
themes, Chinese LuCI, timezone) follows the upstream build.

## What it produces

`dist/immortalwrt-<wrt>-k<stable>[-k<opt-in>...]/assets/v<wrt>/` — the files the portable
installer and the device updater expect, with `SHA256SUMS`:

| file | how it is obtained |
|---|---|
| `mu300-kernel.tar.gz` | reused byte-for-byte from the upstream release (the vendor 5.4 kernel) |
| `mu300-kernel-<lts>.tar.gz` | **built here** from the kernel.org longterm source |
| `mu300-kernel-<stable>.tar.gz` | **built here** from the newest kernel.org point release of the series pinned in `inputs/pins.json` (`kernels.stable_series`, currently 7.2): the default mainline kernel |
| `mu300-kernel-<opt-in>.tar.gz` | **built here** the same way for each `kernels.extra_series` (currently 7.3); a device runs it only after `mu300-update kernel 7.3` |
| `mu300-openwrt-rootfs.tar.gz` | **built here**: ImmortalWrt base + the port's overlays + customization |
| `mu300-update` | the pinned tree's own updater with `scripts/local-adaptations.patch` (the same file the rootfs carries; it offers 5.4, 6.18, 7.2 and 7.3) |
| `SHA256SUMS` | generated here |

The image ships Chinese LuCI, Argon as the default theme with Aurora retained, the
custom Argon login background from `assets/argon-bg1.webp`, the proxy/utility stack listed
below, and Asia/Shanghai with `country=CN`. It contains no vendor firmware, no Android
subset, no GPU blobs, no device credentials and no host keys; those stay on the device and
are added by the installer.

## Included proxy/utility stack

The packages below are installed by `scripts/customize-rootfs.sh`. Official feed packages
come from ImmortalWrt 25.12.2; the others are pinned prebuilt release assets in
`inputs/packages.json`, verified by SHA-256 before use.

| package(s) | version | source |
|---|---|---|
| `luci-app-passwall` + `luci-i18n-passwall-zh-cn` | 26.12.13-r1 | ImmortalWrt 25.12.2 luci feed |
| `luci-app-passwall2` + zh-cn | 26.12.1-r1 | Openwrt-Passwall/openwrt-passwall2 release `26.12.1-1` |
| `luci-app-ssr-plus` + zh-cn | 198-r8 | fw876/helloworld release `v198.8` |
| `mihomo`, `xray-core`, `dns2tcp`, `ipt2socks`, `lua-neturl` | 1.19.35-r5, 26.11.9-r7, 1.1.2-r3, 1.1.4-r2, 1.3.1 | fw876/helloworld release `v198.8` |
| `honk`, `luci-app-honk` | 2026.12.24-r1, 2026.12.24.1-r1 | kenzok8/openwrt-honk release `v2026.12.24.1` |
| `quickfile`, `luci-app-quickfile` + zh-cn | 1.0.16-r1, 1.0.0-r1 | wkccd/quickfile release `v2026.05.23` |
| `nikki`, `luci-app-nikki` + zh-cn | 2026.12.12-r1, 1.27.0-r1 | nikkinikki-org/OpenWrt-nikki release `v1.27.0` |
| `adguardhome` | 1.0.3-r1 | ImmortalWrt 25.12.2 packages feed |
| `luci-app-adguardhome`, `luci-i18n-adguardhome-zh-cn` | 1.1.1-r1, 0 | sirpdboy/luci-app-adguardhome release `v1.1.1` |
| `shadowsocksr-libev-ssr-{local,redir,server}` | 2.5.6-r13 | passwall2 release packages zip |
| `3proxy` | 0.9.5-r5 | ImmortalWrt 25.12.2 packages feed |

The mainline kernel fragment is extended with the features these packages need (the same
features the current upstream port enables): `NETFILTER_NETLINK_QUEUE`, `NFT_QUEUE`,
`NETLINK_DIAG`, `DUMMY`, `NET_ACT_BPF`, `NET_SCH_HTB`, `NET_SCH_TBF`, `NET_CLS_BASIC`, and the
iptables `TPROXY`/`SOCKET`/`REDIRECT` targets. They are built into the kernel image rather
than as modules: this harness's kernel bundles carry only the port's out-of-tree vendor
modules, so an in-tree `=m` feature would be built but never shipped. The upstream config
checker fails the build if an option is silently dropped, and `verify-output.py` checks the
built-in feature names in every mainline bundle. **Use the default mainline kernel (7.2)**
for the proxy packages; the vendor 5.4 kernel bundle is reused as-is and does not carry these
additions. The 6.18 and 7.3 mainline bundles do carry them.

Not included in this batch: `dae`/`daed`/`luci-app-daede` (they need a BTF/eBPF kernel;
the current pinned kernel configuration has no BTF, and the daed path on F50 is reported
unstable upstream), `lucky` (needs an aarch64 binary/LuCI package build), and the x86
firmware's cosmetic customizations (passwall logo images, custom translations, ssr-plus
status-bar dark mode). The installed services are not enabled or configured by default;
configure them in LuCI after boot.

Every input is checked against a pinned digest (or kernel.org's / ImmortalWrt's own
`sha256sums`) before it is used, and the finished set must pass `scripts/verify-output.py`
plus its four regression tests — a build that fails either gate publishes nothing.

## Triggers

| trigger | behaviour |
|---|---|
| `schedule` (daily 03:00 UTC) | resolves the current versions and builds **only if one changed** since the last successful build |
| `workflow_dispatch` | manual; can force a rebuild or override the kernel / ImmortalWrt versions and the upstream commit |
| `push` to `main` | when `scripts/**`, `assets/**`, `inputs/**` or the workflow itself changes |

The build record lives in `state/last-build.json`, so the daily run is a no-op until a
dependency moves or the local customization (`scripts/**`, `assets/**`, `inputs/**`)
changes. Override examples for a manual run: `kv_stable=7.3.1`, `wrt_ver=25.12.3`,
`upstream_ref=<commit>`.

## How it runs

`runs-on: ubuntu-24.04-arm` — an **aarch64** runner, so Nothing is emulated: the kernel,
the out-of-tree vendor modules (31 of them) and the rootfs assembly all run natively, and
no cross compiler is needed. The repository therefore has to be **public**: the free ARM64
runners are not available to private repositories.

An x86_64 host works as well (`scripts/ci-build.sh` detects the architecture and
cross-compiles); that path additionally needs qemu/binfmt for the rootfs assembler.

```bash
# locally, with Docker available
WORK=$PWD bash scripts/ci-build.sh
```

Useful environment variables: `KV_STABLE`, `KV_LTS`, `WRT_VER`, `MU300_UPSTREAM_REF`,
`MU300_BUILD_JOBS` (1..8), `MU300_BUILD_IMAGE`, `MU300_KERNEL_MIRRORS`.

The prebuilt plugin APKs in `inputs/packages.json` are downloaded and SHA-256 checked in
`scripts/ci-build.sh`, then copied to `/custom/packages` and installed by the rootfs
assembly. Their kernel-module dependencies come from the armsr feed and install inert
6.12.x modules; the assembler deletes those foreign module directories, while the
mainline MU300 bundles above carry the matching features.

## Installing or updating on the device

The release assets are the MU300 set — rootfs tarball, kernel bundles and `mu300-update` —
not an OpenWrt sysupgrade image. F50/MU300 runs Linux beside Android; install it with the
upstream [mu300-linux](https://github.com/dikeckaan/mu300-linux) installer or the device
updater. Never run OpenWrt `sysupgrade` or flash a stock/whole-disk image.

On a device already running a mu300 Linux system (OpenWrt or ImmortalWrt):

```sh
sudo MU300_REPO=zrxk/f50-immortalwrt MU300_RELEASE=<release-tag> \
  mu300-update apply openwrt
reboot
```

`mu300-update apply` keeps the device on its installed kernel series; choose another with
`mu300-update kernel <series>` first. For a fresh device, use the mu300-linux installer and
set `MU300_REPO=zrxk/f50-immortalwrt` and `MU300_RELEASE=<release-tag>`. The rootfs keeps
the port's own network defaults (it does not copy the x86 build's `192.168.1.2` LAN
address). Back up the device first and keep Android bootable.

`quickfile` pulls `luci-nginx`; `99-fix-nginx-quickfile` adds the nginx `_lan` server that
includes quickfile's locations and ensures nginx/uwsgi are enabled and uhttpd is disabled.
Use the default 7.2 mainline kernel for the proxy stack; the 5.4 vendor kernel bundle does
not carry the extra kernel features.

## Requirements

- Docker, git, curl, python3 and the usual coreutils.
- Network access to kernel.org (a mirror is used as a fallback; the digest always comes
  from kernel.org), downloads.immortalwrt.org, and GitHub.
- For the rootfs assembly the host needs to run aarch64 containers (native ARM64 runner,
  or qemu/binfmt on x86_64).

## Credits and licensing

The port itself — kernel patches, out-of-tree drivers, overlays, installer — is
[dikeckaan/mu300-linux](https://github.com/dikeckaan/mu300-linux), MIT licensed (its kernel
and driver sources are GPL-2.0). This build checks it out from a verbatim mirror,
[PwnKY/mu300-linux-pin](https://github.com/PwnKY/mu300-linux-pin), because upstream deleted
the branch the pinned commit was the tip of; the mirror's `NOTICE.md` records the provenance,
the licence split, and the one thing it leaves out (`stock/`, whose rights the upstream
README reserves for ZTE/Unisoc). The ImmortalWrt base is an OpenWrt fork and keeps its own
licences. See `PROVENANCE.md` for the exact sources, digests and what is rebuilt versus reused.

This repository is an independent build harness around that work; it is not affiliated
with ImmortalWrt, OpenWrt or the upstream author.
