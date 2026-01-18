---

# Downloader ✅️
1. Instagram - `Dl_IG`
2. Spotify - `Dl_SPOTIFY`
3. X - `Dl_X`
4. youtube - `Dl_YT`
5. CapCut - `Dl_CC`
6. yt-search - `Dl_YTS`
7. TikTok - `Dl_TT`
8. AIO - `Dl_AIO`
9. Facebook - `Dl_FB`
10. Mediafire - `Dl_Mediafire`
11. Google Drive - `Dl_GDRIVE`
12. Capcut - `Dl_CC`

# Anime ✅️
1. Loli - `A_Loli`
2. Waifu - `A_Waifu`
3. Wallpaper - `A_Wall`

---

Basic usage example:

```js
import ness from 'ness-downloader';

(async () => {
  try {
    const data = await ness.Dl_YTS('search query');
    console.log(data);
  } catch (err) {
    console.error('Error:', err.message);
  }
})();
```