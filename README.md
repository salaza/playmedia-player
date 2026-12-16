# PlayMedia YouTube Wrapper (`player.html`)

Hosting `player.html` on any static HTTPS host (GitHub Pages, Cloudflare Pages, etc.) enables:
- Edge-to-edge YouTube playback starting cleanly at `0:00` once loaded
- Real YouTube video titles shown in in-game chat
- Automatic fallback to `youtube.com/watch` when a video blocks embeds (Error 101 / 150 / 153)
- Instant end detection with no YouTube autoplay-next countdown

## Setup (3 steps)

1. **Host `player.html` over HTTPS**
   - **GitHub Pages**: Push `player.html` to a GitHub repository, open **Settings -> Pages**, deploy from your branch, and copy the URL (e.g. `https://<user>.github.io/<repo>/player.html`).
   - **Cloudflare Pages**: Upload the `web/` folder in Cloudflare Pages and copy the deployed `.../player.html` URL.
2. **Set `PlayerHostUrl` in PlayMedia**
   - Open `Assets/playmedia/scripts/PlayMediaSource.csx` and set:
     ```csharp
     public const string PlayerHostUrl = "https://<user>.github.io/<repo>/player.html";
     ```
3. **Save & reload**
   - All `!media` and `!ytplay` YouTube requests will now use the wrapper automatically and fall back to `/watch` if an embed error occurs or `PlayerHostUrl` is empty.
