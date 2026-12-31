# DuoFM

A music player for the **Commodore Callback 8020**. It plays your music two
songs at a time with DuoPlay, or as playlists with shuffle and repeat, and
plays podcasts and audiobooks (with chapters) from where you left off. It
plays the phone's FM radio with nine presets, and comes with C64, Amiga,
PET and VIC-20 themes and visualizers. It can also stream to a
Commodore 64 Ultimate over Wi-Fi (experimental), with the visuals on the
C64's screen. Everything works with the D-pad.

<table>
  <tr>
    <td align="center"><img src="screenshots/c64.png" width="280" alt="DuoFM's player in the C64 theme"><br>C64 · BARS</td>
    <td align="center"><img src="screenshots/amiga.png" width="280" alt="DuoFM's player in the Amiga theme"><br>Amiga · COPPER</td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/pet.png" width="280" alt="DuoFM's player in the PET theme"><br>PET · SCOPE</td>
    <td align="center"><img src="screenshots/vic20.png" width="280" alt="DuoFM's player in the VIC-20 theme"><br>VIC-20 · VOICES</td>
  </tr>
</table>

**[Download the latest release](https://github.com/wjadams2/duofm/releases/latest)**
(the `.aarch64.rpm` file)

## Install on the Callback

1. On the phone, go to **Settings → System → Untrusted software** and turn on
   **Allow untrusted software**.
2. Connect the phone to your computer with a USB-C cable, unlock it and
   choose **MTP** mode. Copy the RPM into its `Downloads` folder.
3. On the phone, go to **Settings → System → Storage → User data → Options →
   File manager**. Open `Downloads`, select the RPM and confirm.

DuoFM appears in the app grid. To uninstall, long-press its icon.

## Updates

DuoFM checks for new releases by itself (**Settings → Updates**). When
there's one, it downloads it to `Downloads`. Install it as in step 3.

## Adding music

Copy your music onto the SD card, in any folders you like. FLAC, MP3, Ogg,
Opus, AAC/M4A/M4B, WAV, AIFF and APE all play. Playlists (`.m3u` and `.m3u8`)
in those folders show up under Library → Playlists. Put podcasts in a
folder named `Podcasts` and audiobooks in one named `Audiobooks` (or tag
them with the genre Podcast or Audiobook): they get their own lists under
Library.

## Help

[Open an issue](https://github.com/wjadams2/duofm/issues) or email
duofmsupport@gmail.com.

## License

Free to download, use and share unmodified. See [LICENSE](LICENSE).
© 2026 Whiskey Alpha Productions.
