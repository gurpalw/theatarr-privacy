# Theatarr privacy policy

*Last changed: 30 December 2026*

This is the privacy policy of Theatarr, an iPhone and iPad app for managing your own Sonarr, Radarr, Bazarr, Overseerr (or Seerr) and SABnzbd servers.

Theatarr collects nothing about you. It has no accounts, no ads, no analytics and no tracking, and we run no server that it talks to. What the app saves, it saves on your own device. We store none of it and can't see it. Apple can send us [crash reports and what testers send](#crash-reports-and-test-versions).

## What stays on your device

- **Server addresses, the names you give servers, and settings** are saved in the app. They are part of your device's backups, if you make them.
- **Your subscription,** if you have one: the app saves when it was last paid for or refunded, and until when it is valid. This is part of your device's backups too.
- **Your services' keys** are saved in the iOS Keychain, on that device only. They don't sync to iCloud, and a backup can't restore them on another device.
- **Codes for a login page in front of a server,** such as Cloudflare Access, if you enter any: the app saves them, with the names of their headers, in the iOS Keychain in the same way as the keys.
- **A copy of your library** is kept, so that it shows at once and also without your server. It holds what Sonarr and Radarr say about your movies and series, such as titles, tags and the folders they are in. It holds no keys and isn't part of backups.
- **Posters** of the titles in your library are kept for as long as the title is in it. Other artwork from Sonarr and Radarr is deleted after 30 days, the next time the app starts. iOS or the app can delete pictures sooner to save space. None of them are part of backups.
- **Titles in your device's search.** Unless you turn this off in Settings, the app gives iOS the titles in your library, each with its year, whether it is a movie or a series, and a small poster, so that you can find them in the search of your iPhone or iPad. This stays on your device, and holds no keys and no server addresses. Turning it off, or removing a server or title, takes them out again.

## What the app connects to

- **Your own servers.** The app sends your keys and requests only to the servers you enter or choose. Once a key is saved, it is sent only to the address it was saved for. If you enter codes for a login page in front of a server, the app sends them with its requests to that server's address, and to no other server. While you set the server up, they are sent before the key, because the login page would stop the app otherwise.
- **Servers without HTTPS.** If a server doesn't answer over HTTPS, the app can connect without it, but only to a private address, such as 192.168.1.20, or a `.local` name. It first checks there, without your key, whether the server answers, and sends the key only after you agree. The key is then sent unencrypted, so anyone on the same network could read it and control that server. The same goes for codes for a login page: the app asks you before it sends them without HTTPS. This can happen on other Wi-Fi too, such as in a hotel. The app can't tell which network you are on, so it sends the key to the same address there, and another device could have that address. A VPN can't always prevent that. We recommend HTTPS.
- **Your local network,** if you ask the app to look for servers there. What it finds is used on your device only.
- **Picture sites.** Some pictures of titles and people come straight from `image.tmdb.org` or `artworks.thetvdb.com`. As with any website, those sites see your internet address and which pictures you load. They get no key and no server address from the app. Their own policies apply: [TMDB](https://www.themoviedb.org/privacy-policy) and [TheTVDB](https://thetvdb.com/privacy-policy).

Links to other sites and apps, such as IMDb, Rotten Tomatoes, YouTube, Tailscale and GitHub, open only when you tap them. Those have their own policies too.

## Crash reports and test versions

- **From the App Store:** if you choose in iOS Settings to share analytics with app developers, Apple may send us crash reports and usage figures. You can turn that off there at any time.
- **From TestFlight:** Apple always shares crash reports and usage figures of test versions with us, such as how often you opened the app. They can come with your name and email address, unless you joined through a public link. If you send feedback, we get that too, with any screenshot you add and details about your device. A screenshot can show your titles and server names, so look at it before you send it. To stop this, stop testing Theatarr in the TestFlight app. [Apple's page on TestFlight](https://www.apple.com/legal/privacy/data/en/test-flight/) says more.

## The subscription

The app has no subscription yet. This part is about one that is planned.

The extra app icons will need a subscription, which you buy from Apple in the App Store. Everything else in the app is free. Apple takes the payment and handles your payment details, and we never get those. The app asks iOS for the price and whether your subscription is active, and doesn't send the answer to us or anyone else. Apple keeps its own record of your purchase, and gives us reports on sales that don't say who you are. [Apple's privacy policy](https://www.apple.com/legal/privacy/) covers what Apple does.

**Deleting the app doesn't end the subscription.** Apple keeps charging you until you cancel it: open the App Store, tap your account, then Subscriptions.

## Deleting your data

- Remove a server in Settings to delete its address, its key and any codes for its login page, the copy of its library and all saved artwork. Artwork from your other servers is then loaded again. Changing a server's address does the same for the old address. A few choices, such as the folder you last added a title to, stay on your device until you delete the app.
- Delete the app to delete everything it saved, except keys and codes for login pages. iOS can keep those in the Keychain after that. Theatarr deletes any it finds when it is installed and opened again.
- A subscription goes on after you delete the app. Cancel it in the App Store.
- Backups you made earlier can still hold server addresses and settings until you delete those backups.

We store nothing from the app ourselves. Apple keeps the crash reports and the TestFlight feedback that it shares with us.

## Changes and questions

Changes to this policy appear on this page, and its [history](https://github.com/gurpalw/theatarr-privacy/commits/main/README.md) shows what changed. For questions, [open an issue](https://github.com/gurpalw/theatarr-privacy/issues). Issues are public, so leave out addresses, keys and codes.
