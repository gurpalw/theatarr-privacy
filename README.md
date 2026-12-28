# Theatarr privacy policy

*Last changed: 28 December 2026*

This is the privacy policy of Theatarr, an iPhone and iPad app for managing your own Sonarr, Radarr, Bazarr, Overseerr and SABnzbd servers.

Theatarr collects nothing about you. It has no accounts, no ads, no analytics and no tracking, and we run no server that it talks to.

## What stays on your device

- **Server addresses and settings** are saved in the app. They are part of your device's backups, if you make them.
- **Your services' keys** are saved in the iOS Keychain, on that device only. They don't sync to iCloud, and a backup can't restore them on another device.
- **Posters and artwork** from Sonarr and Radarr are kept for up to 30 days, outside backups.

## What the app connects to

- **Your own servers.** Your addresses, keys and requests go only to the servers you add. A key is sent only to the address it was saved for.
- **Your local network,** if you ask the app to look for servers there. What it finds is used on your device only.
- **Picture sites.** Some pictures of titles and people come straight from `image.tmdb.org` or `artworks.thetvdb.com`. As with any website, those sites see your internet address and which pictures you load. They get no key and no server address from the app. Their own policies apply: [TMDB](https://www.themoviedb.org/privacy-policy) and [TheTVDB](https://thetvdb.com/privacy-policy).

Links to other sites and apps, such as IMDb, Rotten Tomatoes, YouTube, Tailscale and GitHub, open only when you tap them. Those have their own policies too.

If you choose in iOS Settings to share analytics with app developers, Apple may send us crash reports and usage figures. You can turn that off there at any time.

## Deleting your data

- Remove a server in Settings to delete its address, its key and all saved artwork.
- Delete the app to delete its settings and artwork. iOS can keep keys in the Keychain after that. Theatarr deletes any it finds when it is installed and opened again.

We hold no data about you, so there is nothing for us to delete.

## Changes and questions

Changes to this policy appear on this page, and its [history](https://github.com/gurpalw/theatarr-privacy/commits/main/README.md) shows what changed. For questions, [open an issue](https://github.com/gurpalw/theatarr-privacy/issues). Issues are public, so leave out addresses and keys.
