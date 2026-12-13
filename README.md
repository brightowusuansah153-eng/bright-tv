# Bright TV

**Your world. Your channels. One screen.**

Bright TV is a responsive live-TV directory and HLS-capable web player starter. It is designed for Vercel hosting.

## Features
- Responsive dark interface for desktop and mobile
- Channel catalogue loaded from `channels.json`
- Category filters and search
- Browser-saved favourites
- HLS playback through hls.js, plus native MP4 playback
- Player modal with keyboard dismissal

## Add your channels
Edit `channels.json`. Replace the sample entry with streams that you own or are expressly authorised to embed and distribute.

Example:
```json
[
  {
    "id": "my-channel",
    "name": "My Channel",
    "description": "Official live stream",
    "category": "Ghana",
    "country": "GH",
    "logoText": "MC",
    "streamUrl": "https://your-authorised-host.example/live/index.m3u8",
    "streamType": "hls"
  }
]
```

Use a stable unique `id`. Supported `streamType` values include `hls` and `mp4`. The player cannot bypass DRM, geo-blocking, authentication, or provider restrictions. Publicly reachable playlists are not automatically licensed for redistribution. Obtain permission and comply with each broadcaster's terms before listing or embedding a stream.

## Deploy
This is a static site and can be deployed directly to Vercel:
1. Import this GitHub repository into Vercel.
2. Leave the framework preset as **Other**.
3. Leave build command and output directory blank.
4. Deploy.

No environment variables or server-side database are required for this starter.

## Project structure
- `index.html` — page structure
- `styles.css` — responsive design
- `app.js` — channel rendering, search, favourites and playback
- `channels.json` — editable channel catalogue
