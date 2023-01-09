# Audio Stack
The audio stack used for audio playback is as follows.

![image](https://user-images.githubusercontent.com/18737124/211288061-c6e86c8a-88c3-40eb-8454-7e69f1d34ce8.png)

The NAudio library is leveraged pretty heavily here, as well as some other libraries that extend NAudio.
We have:

- `VorbisWaveReader`: needed to decode OGG Vorbis audio files; NAudio only natively supports MP3 and WAV.
- `SoundTouchWaveStream`: third-party package used to control playback speed.
- `SampleChannel`: used to control song playback volume (without setting global volume on the audio output device!)
- `WasapiOut`: outputs audio to WASAPI for low-latency playback. Shared mode is used as a courtesy to the rest of the OS.

# Note Playback

TODO