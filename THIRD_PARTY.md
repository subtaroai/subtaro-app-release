# Third-party notices

Subtaro uses these components. Each remains under its own licence. The same list is in the app, under Settings, About.

## Programs inside the app
| Component | Used for | Licence |
|---|---|---|
| FFmpeg and FFprobe (static builds, include libx264) | Reading video and audio, and saving videos with subtitles | GPL v3. Source code: [ffmpeg.org](https://ffmpeg.org) |
| libass | Drawing subtitles on the video | ISC |
| whisper.cpp, ggml and @fugood/whisper.node | Turning speech into text on your computer | MIT |
| ONNX Runtime (onnxruntime-node) | Running the voice and music separation model | MIT |
| Electron (includes Chromium and Node.js) | The app window | MIT, with the licences of Chromium and Node.js |
| electron-updater | Offering new versions | MIT |
| React, Zustand, Tailwind CSS, Framer Motion, lottie-react, Recharts, clsx | The screens | MIT |
| Lucide icons | Icons | ISC |

## Models downloaded the first time you set up Subtaro
These are not inside the installer. Subtaro downloads them from their public sources and checks each file.

| Model | Used for | Licence |
|---|---|---|
| OpenAI Whisper (converted for whisper.cpp) | Writing the subtitles | MIT |
| Silero VAD | Skipping the quiet parts | MIT |
| UVR MDX-Net voice separation model | Separating the voice from music | See the Ultimate Vocal Remover project |

## Fonts
Inter, Geist Mono, Montserrat, Poppins, Noto Serif, Noto Sans Devanagari, Bebas Neue and Anton are under the SIL Open Font Licence 1.1. Roboto is under the Apache License 2.0. The licence texts are included with the app.

## Made for Subtaro
The logo, interface animations, sounds and the ten profile pictures were made for Subtaro.
