## HTML Audio and Video

### `<video>` — Video player element

- The `<video>` element is used to embed video content natively on a webpage.
- It acts as a container for video streams or source files.
- It requires attributes to show playback controls or change playback behaviors.

### `<audio>` — Audio player element

- The `<audio>` element is used to embed sound files natively on a webpage.
- It creates a standard audio player interface for music, podcasts, or sound clips.
- Like the video tag, it uses simple attributes to control the user interface.

### `<source>` — Media source element

- The `<source>` element lives inside `<video>` or `<audio>` tags.
- It specifies the path (`src`) and the file type (`type`) of the media asset.
- The type for MP4 is `video/mp4`, and for MP3 it is `audio/mpeg`.
- You can list multiple `<source>` tags so the browser can choose the first format it supports.

### Special Attributes

- `controls` — Displays the native browser interface buttons like play, pause, volume, and fullscreen.
- `autoplay` — Starts playing the video or audio file automatically as soon as the page loads, if the browser allows it.
- `muted` — Silences the audio track by default.
- `loop` — Makes the media automatically restart from the beginning whenever it reaches the end.
- `poster=""` — Sets an image to display before the video starts playing. Only for `<video>`.
- `preload=""` — Suggests how much data to download on page load (`none` for no data, `metadata` for basic info like the length, `auto` for the full file).

### Small differences

- `<video>` can use `width` and `height` attributes. They are optional, but they stop the page from jumping while the video loads.
- `<audio>` has no `width` attribute, but CSS can change its width.
- `src` can be placed directly on the main tag for simple files, but using nested `<source>` tags is safer for cross-browser support.
- Browsers usually block `autoplay` with sound, for both audio and video. A muted video can usually autoplay.
