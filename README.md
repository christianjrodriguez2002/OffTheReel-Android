# OffTheReel for Android

Save videos, playlists and whole channels from YouTube to your phone so you always have a copy.

Made by Roki Rodriguez.

Looking for the PC version? See [OffTheReel for Windows](../../../OffTheReel-Windows).

## Download

Get `OffTheReel-x.x.apk` from [Releases](https://github.com/christianjrodriguez2002/OffTheReel-Android/releases/latest) and install it.

## Use

1. In the YouTube app, tap **Share** on a video, playlist or channel and pick **Save with OffTheReel**. It starts saving right away without opening the app. You can also paste a link in the OffTheReel app.
2. In the app, tap the reel to download. Tap it again to stop.

The first time, it asks for storage access so it can save to your Download folder.

Each link shows its title, channel and thumbnail before you download. While it runs, the reel fills with tape and you can see what's saving, how fast, and how long is left.

Videos go to `Download/OffTheReel`, in a folder for each channel. Tick **Extras** on a link to also save its thumbnail, description and subtitles. Change whether new links start with Extras on in **Settings**.

Pick the video quality under the Video and MP3 switch. MP3s are always saved at the highest quality.

Turn on **Cut sponsor segments** in Settings to remove sponsor reads using SponsorBlock. Turn off **Save when you share** if you'd rather the share button only add the link.

## Library and watching channels

Tap the shelf icon at the top to open the **Library**: everything you've saved, with thumbnails, grouped by channel. Search by title or channel. Tap anything to play it, or use its menu to share or delete it. A deleted video can be saved again later.

Videos that didn't save show up at the top of the Library with a retry button.

Tap **Watch** on a channel link and OffTheReel checks that channel once a day on Wi-Fi and saves new uploads on its own. Watched channels are listed in the Library with when they were last checked. Tap **Check now** to check right away, or **Stop** to stop watching.

## Good to know

- Downloads keep going with the screen off. Stop them from the notification.
- Stopping is safe. Download again later and it continues where it left off.
- Adding a channel again only downloads its new videos.
- Links you add while a download is running join the same run.
- If you copy a YouTube link and then open the app, it offers to add it.
- It keeps its downloader up to date on its own, and tells you when a new version of OffTheReel is out.

## Disclaimer

OffTheReel is for keeping personal copies of videos you have the right to save, such as your own uploads or content whose license allows it. Downloading from YouTube may go against YouTube's Terms of Service, and you are responsible for how you use this app.

OffTheReel is not affiliated with, endorsed by or sponsored by YouTube or Google. YouTube is a trademark of Google LLC.

## Credits

- [yt-dlp](https://github.com/yt-dlp/yt-dlp), the downloader (Unlicense)
- [youtubedl-android](https://github.com/yausername/youtubedl-android), which runs yt-dlp on Android (GPL-3.0)
- [FFmpeg](https://ffmpeg.org/), for merging and converting (GPL)
- [QuickJS](https://bellard.org/quickjs/), which yt-dlp needs for YouTube (MIT)
- [Coil](https://github.com/coil-kt/coil), for loading thumbnails (Apache-2.0)
- [SponsorBlock](https://sponsor.ajay.app/), for the optional sponsor cutting (data under CC BY-NC-SA 4.0)
- [Archivo](https://github.com/Omnibus-Type/Archivo), the typeface (SIL Open Font License, see `licenses/Archivo-OFL.txt`)

## License

OffTheReel for Android is released under the [GNU General Public License v3.0](https://github.com/christianjrodriguez2002/OffTheReel-Android/blob/main/LICENSE).
