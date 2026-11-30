# Hum

A Spotify-style music player that runs in your browser: home, search, library, playlists, liked songs, queue, shuffle and repeat.

- **YouTube:** search all of YouTube and play songs in YouTube's official embedded player. Needs your own YouTube Data API key.
- **Your files:** add MP3, M4A, WAV, OGG or FLAC files. They're stored in your browser only.
- **Demo songs:** 10 invented tracks that the app synthesizes in the browser.

## Connect YouTube

1. Open [Google Cloud Console](https://console.cloud.google.com/) and create a project.
2. Go to **APIs & Services → Library**, search for **YouTube Data API v3** and enable it.
3. Go to **APIs & Services → Credentials → Create credentials → API key**.
4. Edit the key:
   - **Application restrictions:** choose *Websites* and add `https://alfredyounes3-spec.github.io/*`
   - **API restrictions:** choose *Restrict key* and select *YouTube Data API v3*
5. In Hum, tap the gear icon, then paste the key and choose **Save and test**.

Don't put the key in this repository. Hum stores it only in your browser. The free quota allows about 100 YouTube searches a day.

## Notes

- YouTube songs play through YouTube's own player, which stays visible while a song plays. Ads may appear, and on phones playback usually stops when you lock the screen or switch apps.
- Some videos can't be played outside YouTube. Hum skips those.
- Likes, playlists and uploads are saved in your browser on that device only.

YouTube features use YouTube API Services. By using them you agree to the [YouTube Terms of Service](https://www.youtube.com/t/terms). See the [Google Privacy Policy](https://policies.google.com/privacy).
