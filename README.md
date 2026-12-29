# Candace TV

A dark [Scyfin](https://github.com/loof2736/scyfin) theme for Jellyfin Web. A lakeside broadcast station greets you at sign-in. Inside, sage controls and warm serif headings frame the library.

![Candace TV sign-in at sunset with a broadcast tower above a mountain lake](images/login.png)

## Install the theme

Tested with Jellyfin Web **10.11.11**. You can use Jellyfin's [built-in custom CSS](https://jellyfin.org/docs/general/clients/css-customization/) without installing a plugin.

1. Open **Dashboard → Branding** for everyone, or **Settings → Display** for one browser.
2. Paste the line below at the **top** of **Custom CSS code**. It imports the base Scyfin theme and its compact drawer. Keep your existing sign-in rules below it.
3. Save and reload. To switch back, remove the import.

```css
@import url("https://cdn.jsdelivr.net/gh/kaashmonee/scyfin@main/CSS/theme-candace.css");
```

This URL follows `main`. Replace `main` with a commit SHA to pin a version. The screenshots show a server with its own Authelia sign-in button and [startup logos](#self-host-the-theme-and-startup-logos). The theme leaves authentication to your server.

## Browse the library

![Desktop library with a fixed sidebar, three collections and a row of films](images/homepage.png)

The drawer collapses on smaller screens. Tap any screenshot to see it at full size.

<p align="center">
  <img src="images/login-mobile.png" width="31%" alt="Candace TV sign-in on a phone">
  <img src="images/homepage-mobile.png" width="31%" alt="Phone library with horizontal rows of cover art">
  <img src="images/details-mobile.png" width="31%" alt="Phone title page with playback controls">
</p>

<details>
<summary>Desktop title page</summary>

![A desktop title page with the poster, playback controls and similar titles](images/details.png)

</details>

## Self-host the theme and startup logos

Jellyfin displays the [wordmark](CSS/candace/banner.png) or [cartoon portrait](CSS/candace/icon.png) before it loads custom CSS. To use both logos and serve the theme without a CDN, put this checkout in `scyfin/` next to your Compose file. Add these read-only mounts to the existing Jellyfin service, keeping its media and config mounts.

```yaml
services:
  jellyfin:
    volumes:
      - ./scyfin/CSS:/jellyfin/jellyfin-web/scyfin:ro
      - ./scyfin/CSS/candace/banner.png:/jellyfin/jellyfin-web/banner-light.b113d4d1c6c07fcb73f0.png:ro
      - ./scyfin/CSS/candace/icon.png:/jellyfin/jellyfin-web/icon-transparent.baba78f2a106d9baee83.png:ro
      - ./scyfin/CSS/candace/favicon.ico:/jellyfin/jellyfin-web/favicon.bc8d51405ec040305a87.ico:ro
      - ./scyfin/CSS/candace/touchicon.png:/jellyfin/jellyfin-web/touchicon.f5bbb798cb2c65908633.png:ro
      - ./scyfin/CSS/candace/manifest.json:/jellyfin/jellyfin-web/manifest.json:ro
      - ./scyfin/CSS/candace/icon.png:/jellyfin/jellyfin-web/notificationicon.d6ecf2254db85ff3b545.png:ro
```

Recreate the Jellyfin container to apply the mounts. For Jellyfin Web served at `/web/`, use this import in place of the CDN import.

```css
@import url("/web/scyfin/theme-candace.css");
```

The two destination filenames match the official Jellyfin 10.11.11 image. When upgrading, check the filenames in the web client's `.splashLogo` rules. Test both a phone and a desktop with a fresh browser session.

## Credits

This fork builds on [Scyfin by loof2736](https://github.com/loof2736/scyfin) under the [GPL-3.0 license](LICENSE). Screenshots use a sample library with photography from [Unsplash](https://unsplash.com/license).
