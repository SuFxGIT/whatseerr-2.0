# Credits

## The plugin

The OpenWA plugin in this repository (`seerr-notify`) was written by **gunslingerkw** and is published
upstream at **<https://github.com/Alsharad/openwa-seerr-notify>** under the MIT licence.

This repository is a copy of that project, carried under the Whatseerr name so that users of the
retired [Whatseerr](https://github.com/SuFxGIT/whatseerr) bot have one place to land. The original
[LICENSE](./LICENSE) and its copyright line are kept exactly as upstream publishes them.

**Go upstream for the plugin itself:**

- Ongoing development — <https://github.com/Alsharad/openwa-seerr-notify>
- Issues and bugs in the plugin — <https://github.com/Alsharad/openwa-seerr-notify/issues>

## Releases, and what that means

This repository cuts its own releases, so `manifest.json` names **this** repository. The plugin bakes
that value in at build time and its daily update check reads it — an install made from here is
therefore offered updates from here, not from upstream.

The trade-off, stated plainly: **a new upstream release does not reach anyone until it is mirrored
here.** Cutting a release is `npm run check` then `gh release create v<x.y.z> seerr-notify.zip`, with
`manifest.json`, `package.json` and the top `CHANGELOG.md` heading all carrying the same version —
the build script refuses to package otherwise.

Each release here corresponds to the upstream release of the same version number. The packaged zip is
not byte-identical to upstream's: this copy repoints the repository URLs and uses a generic example
LAN address, so its checksum differs.

## The host

[OpenWA](https://github.com/rmyndharis/OpenWA) — the open-source WhatsApp API gateway this plugin runs
inside — is by **rmyndharis**.

## Whatseerr 1.x

The original [Whatseerr](https://github.com/SuFxGIT/whatseerr) (WAHA-based bot, now retired) is by
**SuFx**. Only its name and logo carry over to this repository.
