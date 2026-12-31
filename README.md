# StreameX Tv

Browse movies, series, anime, live channels and sports on Android TV with a standard TV remote. Use the arrow buttons to move the highlight and press **OK** to select. No mouse is needed.

[Install](#installation) · [Watch a movie or series](#watch-a-movie-or-series) · [Remote controls](#remote-controls) · [Switch servers](#switch-servers-and-streams) · [Live TV and sports](#live-tv-and-sports) · [Troubleshooting](#troubleshooting)

> **Movie stuck loading?** Press **Down** to open **Playback source**, select a different server and press **OK**. If the movie is already playing, press **Down**, move right to **Sources** and press **OK**.

## Installation

You’ll need an Android TV or Google TV device running Android 7.0 or later, an internet connection and a remote with arrow, OK and Back buttons. Keep Android System WebView up to date for embedded players.

1. Open **Releases** on this GitHub repository and expand **Assets** under the latest release.
2. Download the TV **APK**. The source code archives are for developers.
3. If you downloaded the APK on a phone or computer, transfer it to the TV.
4. Open the APK with a file manager on the TV. If Android asks for permission to install unknown apps, allow it for that file manager only. You can turn it off again after installation.
5. Select **Install**, then open **StreameX Tv** from the TV’s apps screen.

**Updating an existing installation** — Install the newer TV APK over the existing app to keep your watchlist and progress. Use releases from the same publisher. Uninstalling the app or clearing its storage removes local data.

## Watch a movie or series

1. From **Home**, press **Back** to reach the top menu. Open **Movies**, **Series** or **Anime**. If you know the title, choose the magnifying glass and enter its name.
2. Press **Down** to browse posters. Select one with **OK** to see the story, cast and available actions. Choose **More info** for additional details.
3. Select **Play** for a movie. For a show, open **Episodes**, choose a season, then select an episode.
4. Wait for the player to connect. The upper-left corner shows the current server and stream. If a play symbol appears, press **OK**.

### Save a title or continue watching

- Choose **My List** on a title’s details screen to save it. Select **In My List** to remove it.
- Open **My List** in the top menu to find saved titles and **Continue watching**.
- Choose **Resume** to pick up where you left off or **Start over** to begin again. Resume is available when the player reports progress.

## Remote controls

### Browsing

| Button | Action |
| --- | --- |
| Left / Right | Move between sections, posters or actions. |
| Up / Down | Move between rows, title actions and the top menu. |
| OK | Open a section, view a title or confirm a selection. |
| Page Up / Page Down | Jump across a row of posters on supported remotes. |
| Back | Close details or return to the top menu. From a section’s menu, return to Home. From the Home menu, exit. |

### Movies and episodes

| Button | While the video is playing |
| --- | --- |
| OK | Pause or resume when controls are hidden. Activate the highlighted button when controls are visible. |
| Left / Right | Seek backward or forward 10 seconds when controls are hidden. Move between buttons when they are visible. |
| Up | Show the timeline and main playback controls. |
| Down | Open the tools row for quality, captions, speed, sound and sources. |
| Menu | Open **Playback source** directly if your remote has a Menu button. |
| Back | Close the open menu or controls. Press again when the player is clear to return to the title. |

### Picture, subtitles and sound

Press **Down**, move left or right to a tool and press **OK**.

- **Quality** — Choose **Auto** or an available resolution. A lower resolution may help when playback keeps stopping.
- **Captions** — Choose a subtitle track or turn captions off.
- **Speed** — Change the playback speed.
- **Mute** — Turn sound off or back on.

Available tools, subtitle languages and resolutions depend on the video source.

## Switch servers and streams

A **server** provides a video player. A **stream** is one of the video options within that server. If a video won’t start, you can try another stream without leaving the server.

| Player state | Try another stream | Change server |
| --- | --- | --- |
| Loading or showing an error | Press **Up**. | Press **Down**. |
| Movie or episode playing | Press **Down** and choose **Streams**. | Press **Down** and choose **Sources**. |

Use **Up** or **Down** to highlight an option, then press **OK** once. The marked option is the current selection. If a server has no separate stream list, the player may open **Playback source** instead.

The app can try another stream or server after a playback failure. A slow connection can take time to start, so you can switch manually if the loading screen stays open.

## Live TV and sports

Open **Live TV** and press **Up** from the first channel row to reach the channel tools. Choose **Country**, jump to a category with **Categories**, search by name with **Find channel**, or reload the guide with **Refresh**.

For sports, open **Sports** and select a channel or event under **Live Now**. Live schedules and availability can change.

| Button | During live playback |
| --- | --- |
| Left / Right or Channel Down / Up | Move to the previous or next channel. |
| Down | Open the available playback sources. |
| Up | Open **Quality** on supported live streams. Embedded channels may show stream or source options instead. |
| Back | Close an open menu or return to the channel list. |

## Troubleshooting

| Problem | What to try |
| --- | --- |
| The picture stays black or loading never finishes. | Try another stream or server. If several titles fail, check the connection and update Android System WebView. |
| Playback keeps buffering. | Select **Quality** and try a lower resolution. If only one source buffers, switch sources. |
| Left and Right move between buttons instead of seeking. | Press **Back** once to hide the controls, then try again. |
| Quality options or captions are missing. | Wait for playback to start. Some sources manage quality automatically or have no subtitle tracks. |
| A channel or match is missing. | Check the selected country, refresh the listing and confirm that the event is live. |
| An update won’t install. | Check free space and confirm you downloaded a newer TV release from the same publisher. A test build may use a different signing certificate. |

## Privacy and permissions

StreameX Tv uses internet access to load listings, artwork, playback sources, announcements and update information. The TV stores your watchlist, playback progress and country selection locally. These do not sync with the mobile app.

The app uses Firebase Analytics to measure browsing and playback activity, including playback errors, source changes and quality selections. Its custom analytics events omit search terms, title names and stream URLs. Third-party players and advertising services may process network requests under their own privacy policies. Ads may appear on title pages or within broadcasts.

## Report an issue

When reporting a problem, include the app version, TV model, Android version, the section you opened and the buttons you pressed. For playback problems, mention whether another source worked. Remove personal information and private links from screenshots or logs before posting.

## Content availability

Catalog details, streams and live broadcasts come from third-party services. Availability varies by provider, region and schedule. Use the app only for content you have permission to access.
