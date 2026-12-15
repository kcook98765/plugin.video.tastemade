# Tastemade for Kodi

An unofficial Kodi add-on for browsing Tastemade shows, movies, seasons and
episodes, with optional live TV.

This is an unofficial Kodi add-on developed independently and is not affiliated
with, endorsed by, or sponsored by Tastemade. Tastemade and associated marks
belong to their respective owners. **Tastemade does not support this add-on.**
For reproducible add-on defects, see [Troubleshooting and support](#troubleshooting-and-support).

An eligible Tastemade account and the appropriate content entitlement are
required for playback. This add-on does not bypass subscriptions, purchases,
regional restrictions or DRM. No provider authorization for this integration
has been obtained or is claimed. The unresolved Tastemade terms-of-service
restriction remains a release risk; the project's MIT license does not grant
permission to use provider content, services or marks.

**Kodi Forum:** [Project discussion](https://forum.kodi.tv/showthread.php?tid=389833) for community questions and feedback.

## Tastemade 0.1.1 compatibility

Tastemade add-on version **0.1.1** was tested on Kodi **19.5 Matrix, 20.5
Nexus, 21.3 Omega and 22 RC2 Piers**. It adds Matrix-compatible video metadata
and uses Kodi menu actions for Settings, Verify login and Sign out so those
actions leave the current listing in place. The Settings action still checks
the local account binding when the dialog closes.

The same ZIP installed natively on all four Kodi versions. Fixture browsing
verified episode listings, metadata and artwork. Save and Cancel returned to
the add-on menu without reopening Settings, and saved settings survived a full
Kodi restart. The 262 offline tests and exact ZIP smoke also passed on Python
3.8.20 and 3.12.3.

Those compatibility checks cover offline browsing with fixture data. Provider
access, authentication, media playback and repository updates are outside that
scope. Live TV remains experimental, off by default and limited to the
supported InputStream Adaptive versions on Nexus and Omega.

The installation links below are for published Tastemade **0.1.0** and the
separate **`repository.ai.kodi` installer 0.1.1**.

## Initial 0.1.0 release status

**Tastemade 0.1.0 is published in [kcook-lab-repo](https://github.com/kcook98765/kcook-lab-repo)
for Kodi 21 (Omega) only.** See the
[release notes and recorded limitations](https://github.com/kcook98765/kcook-lab-repo/releases/tag/tastemade-0.1.0).
The frozen package was published on 2026-10-23 UTC (2026-10-22 Pacific).

Retained native playback evidence covers Linux Kodi 21.3 with Estuary:
installation through Kodi Lab's uploaded-plugin workflow, sampled navigation,
login/session reuse, video playback, pause/resume, one forward seek, stop,
sequential logout refusal and fresh authenticated playback. Separately, the
owner reported successful Kodi 21.2 Omega installation from the public
repository under its previous name, but also reported an unresolved add-on
launch error. That installation report does not establish playback acceptance.
The renamed repository installer 0.1.1, standalone add-on ZIP installation and
repository update behavior have not received native acceptance. Retained checks
also passed 261 offline mocked tests and all six static stages for Nexus and
Omega; those checks supply no additional native acceptance.

Genuine provider-session expiry, native overlapping logout and native
missing-artwork fallback remain unobserved. Audible audio was unavailable on the
managed target because it has no audio device. Runtime acceptance remains
false/deferred; publication used the owner's scoped initial-release exceptions,
which expire on 2027-10-22 at 23:59:59 UTC and supply no provider permission.
Live TV remains experimental, off by default and outside the native acceptance
scope. Remote artwork returning 404 has no active fallback/retry.

The installation package is `plugin.video.tastemade-0.1.0.zip` (122,001 bytes),
with SHA-256:

```text
d21af0f89c118c2a4c789b656b27d6211a086cce961dc3501fa4ad00564fce87
```

This online guide has been updated separately. The frozen ZIP retains its
earlier README; its references to source-project Releases and a future
repository predate publication. Use the download locations below; the published
0.1.0 package bytes are unchanged.

## Requirements

- **Published catalog: Kodi 21 (Omega).** Native playback evidence is limited
  to Linux Kodi 21.3/Estuary. The separate Kodi 21.2 report covers installation
  only; other Omega platforms have no native playback acceptance evidence.
- The published 0.1.0 ZIP requires `xbmc.python >=3.0.1`, above Matrix's API
  version. Matrix, Nexus and Piers are excluded from the initial public catalog.
  The 0.1.1 candidate lowers the manifest minimum to `3.0.0`. The documented
  native checks apply to the specific Linux Kodi builds tested.
- An internet connection. Browsing the catalogue does not require signing in.
- An eligible Tastemade account for playback; available content depends on your
  account and location.
- For optional live TV: **InputStream Adaptive 20.3.18 or newer on Nexus**, or
  **21.4.3 or newer on Omega**, from the matching Kodi branch. Availability varies
  by platform and Kodi distribution. VOD does not require InputStream Adaptive.

The add-on is under development. Service changes can affect browsing and
playback; complete reliability across all Kodi platforms is not guaranteed.

## Installation

### Standalone ZIP installation

This GitHub project contains the video add-on source, **not a Kodi repository
add-on**. No source-project Release asset currently exists. Download the
[published Tastemade 0.1.0 ZIP](https://kcook98765.github.io/kcook-lab-repo/packages/plugin.video.tastemade/plugin.video.tastemade-0.1.0.zip)
and its [SHA-256 sidecar](https://kcook98765.github.io/kcook-lab-repo/packages/plugin.video.tastemade/plugin.video.tastemade-0.1.0.zip.sha256)
from kcook-lab-repo. The same frozen ZIP is available as a pinned
[GitHub Release asset](https://github.com/kcook98765/kcook-lab-repo/releases/download/tastemade-0.1.0/plugin.video.tastemade-0.1.0.zip).

1. Download the packaged add-on ZIP and check its SHA-256 against the digest
   above and the published sidecar. Do not use GitHub's **Code → Download ZIP**
   or automatic **Source code** archives as installation packages.
2. Save the ZIP somewhere Kodi can access, such as your device's Downloads folder
   or a network share.
3. In Kodi, open **Settings → System → Add-ons** and enable **Unknown sources**
   if needed. Read Kodi's warning and only install packages from sources you trust.
4. Open **Settings → Add-ons → Install from zip file** and select the downloaded
   add-on ZIP. Wait for the installation notification.
5. Open **Add-ons → Video add-ons → Tastemade**.

Menu wording can vary slightly with your Kodi skin. You can turn Unknown sources
off again after installing; it may be needed again for a later manual update.

### kcook-lab-repo installation (recommended)

The separate [kcook-lab-repo](https://kcook98765.github.io/kcook-lab-repo/)
provides repository installer **0.1.1** and **Tastemade 0.1.0 in the Kodi 21
(Omega) catalog**. Install it entirely inside Kodi:

1. Open **Settings → File manager → Add source**.
2. Enter `https://kcook98765.github.io/kcook-lab-repo/` and name the source
   **kcook-lab-repo**.
3. Open **Settings → Add-ons → Install from zip file**. If prompted, enable
   **Unknown sources** under **Settings → System → Add-ons** and acknowledge
   Kodi's warning.
4. Select the **kcook-lab-repo** source and install
   `repository.ai.kodi-0.1.1.zip`.
5. Open **Install from repository → kcook-lab-repo → Video add-ons →
   Tastemade → Install**. Confirm the Tastemade version is 0.1.0.
6. Open **Add-ons → Video add-ons → Tastemade**.

Alternatively, download the
[repository.ai.kodi-0.1.1.zip installer](https://github.com/kcook98765/kcook-lab-repo/releases/download/repository-0.1.1/repository.ai.kodi-0.1.1.zip)
and its [SHA-256 sidecar](https://github.com/kcook98765/kcook-lab-repo/releases/download/repository-0.1.1/repository.ai.kodi-0.1.1.zip.sha256),
then install the repository ZIP using **Install from zip file**. Its SHA-256 is
`e1dda80a7f734681553583592fb993295b60a5457b066aab059dadcc96b39aee`.

The repository add-on ID remains `repository.ai.kodi` despite the renamed
display name. The repository has catalogs for several Kodi versions, but
Tastemade is published in Omega only. Repository-driven installation allows
Kodi to check for updates according to your update settings. Native update
behavior and installation through the renamed source remain unqualified.

## First-time setup

1. Open **Tastemade → Settings → Account**.
2. Enter your Tastemade email and password, then save the settings with **OK**.
3. Select **Verify login** in the add-on's main menu.
4. Open **Browse → VOD**, choose a programme, then select an episode or video.

Successful login does not guarantee access to every title: the service checks
your entitlement for each video. The add-on reuses its saved viewing session.
Use **Sign out** to clear the local session; this does not sign out other devices.

### Optional live TV

Live TV is **off by default** and requires the matching InputStream Adaptive
20.x version (20.3.18+) on Nexus or 21.x version (21.4.3+) on Omega.

1. Open **Settings → Playback** and enable **Enable live TV (requires InputStream Adaptive)**.
2. Open **Browse → Live TV** and select a channel.
3. If InputStream Adaptive is missing or disabled, follow Kodi's installation or
   enable confirmation. Nothing is installed or enabled without your consent.

If the required InputStream Adaptive version is unavailable on your platform,
live TV cannot start. Update an older installed version through Kodi's Add-ons
manager. Cancelling setup returns to the listing; VOD remains available.

## Browsing

- **VOD** contains the service's available on-demand sections and programmes.
- **Live TV** opens the current channel list directly; browsing it does not enable
  live playback or require InputStream Adaptive.
- Series show season folders when a complete season list can be determined.
  **All episodes** is used when that inventory is incomplete.
- Use **Next page**, **Previous page** and Kodi's **Back** control to navigate.
- Descriptions, episode counts and artwork appear where supported by your skin
  and view. Kodi's normal views and playback controls are left unchanged.

Search and computed playlists are not currently supported. Only entitled,
provider-declared unencrypted HLS streams are supported; there is no download,
ad-filtering or DRM-bypass feature.

## Updates

kcook-lab-repo's Omega catalog is the update feed; updates also depend on
your Kodi update settings. The current published Tastemade version is 0.1.0.
For manual updates, use only a newer reviewed package announced by this project
and choose **Install from zip file**. Source-project Release mirrors are not
currently provided. Installing a newer version with the same add-on ID normally
preserves settings; back up your private profile before updating. Public-origin
installation/update behavior still awaits native testing.

**For earlier testers:** the add-on ID is now `plugin.video.tastemade`. Earlier
development builds used a different ID, so this is a separate installation rather
than an in-place update of those builds. Enter your account settings again and
recreate any favourites or shortcuts. Old settings and sessions are not copied
or removed automatically.

## Troubleshooting and support

- **Login rejected:** check your account details and select **Verify login** again.
  A network failure, subscription restriction or regional block is not necessarily
  an incorrect password.
- **A title will not play:** confirm it is available to your account and location.
  Unsupported or DRM-protected streams cannot be played by this add-on.
- **Live TV will not start:** check the Playback setting and the installed
  InputStream Adaptive version, then try the channel again.
- **A catalogue page fails:** go Back and retry. Service/API changes may require
  an add-on update.

For reproducible problems, use [GitHub Issues](https://github.com/kcook98765/plugin.video.tastemade/issues).
Include the add-on version, Kodi version, operating system, InputStream Adaptive
version if relevant, and the steps and visible error message. **Do not post
credentials, saved profiles or unreviewed logs.**

## Privacy

Saved account settings and viewing sessions are **not encrypted**. Password
masking only hides the on-screen value. Protect your Kodi profile and backups;
do not share the add-on's settings or session files.

The add-on's Python diagnostics omit credentials, tokens and playback URLs, but
native Kodi/InputStream Adaptive logs **can contain media and session URLs**.
Review and redact logs before sharing them. Keep email addresses, passwords,
tokens, cookies and private network/device details out of public reports.

## License and development

The project's add-on code and original bundled artwork are licensed under the
[MIT license](LICENSE.txt). Tastemade content and trademarks belong to their
respective owners. The ZIP contains no video files, provider application code or
programme images. Programme artwork and service data are retrieved at runtime;
their absence from the ZIP does not resolve the provider terms restriction or
grant permission for their display. The bundled icon and background are original
generic artwork, not official branding; see the
[artwork notice](resources/ARTWORK-NOTICE.txt).

Development and testing were assisted by the separate
[Kodi Lab project](https://github.com/kcook98765/kodi-lab).
[Kodi Lab development discussion](https://forum.kodi.tv/showthread.php?tid=388999).

For source checks and packaging guidance, see
[CONTRIBUTING.md](https://github.com/kcook98765/plugin.video.tastemade/blob/main/CONTRIBUTING.md).
