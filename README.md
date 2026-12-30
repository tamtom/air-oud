# Air Oud

Pull glowing strings in the air with your hands and play them with your finger. One web page, free, no account.

**Play it: https://tamtom.github.io/air-oud/**

![Three glowing strings](docs/preview.png)

## How to play

1. **Make a string.** Pinch thumb and index finger with both hands, pull apart, let go. The string stays there.
2. **Play it.** Push it with the tip of your index finger. It bends, then sounds when it slips off.
3. **Change the note.** Pinch one end and move it while you play with the other hand. A shorter string is higher.

No camera? Choose **Play with the mouse**.

## What is inside

- An oud-like sound, made in the browser. No audio samples.
- Four scales: nahawand, hijaz, and two five-note scales.
- *Lamma Bada Yatathanna*, a traditional song: each touch plays the next note.
- Video recording with sound: vertical 9:16 for Reels, TikTok and Shorts, or wide 16:9.

| Key | |
|---|---|
| Space | Record / stop |
| C | Clear everything |
| Z | Remove the last string |
| B | Drums on / off (Lamma Bada only) |
| P | Hear Lamma Bada |

## Privacy

The camera picture is processed in your browser and is not uploaded. The page downloads the hand tracker from jsDelivr and its model from Google when you turn on the camera.

## Use an iPhone as the camera (Mac)

Keep the iPhone near the Mac with Wi-Fi and Bluetooth on. It appears in the **Camera** list on the page.

## Run it yourself

```bash
git clone https://github.com/tamtom/air-oud.git
cd air-oud
python3 -m http.server 8000
```

Open http://localhost:8000. Everything is in `index.html`: no build, no packages to install. The settings are in `CFG` at the top of the script, and they also work in the address: `?mode=tune&tuneAt=1&scale=hijaz`.

It works best in Chrome or Edge on a computer. Bluetooth headphones play the sound late, so use speakers or a cable.

## Credits

- Made by [Omar Altamimi](https://www.instagram.com/omartamimi.ai/).
- Original idea: [@sonicdeadhorse](https://www.instagram.com/sonicdeadhorse/), creator of this move ([video](https://www.instagram.com/reels/Df6dCTnMZkX/)). The code here is written from scratch.
- Hand tracking: [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker).
- Notes of *Lamma Bada*: from the ABC transcription by Jack Campin.

## License

[MIT](LICENSE)
