The FFMPEG consumer records a CasparCG Server channel to a local disk. It uses FFmpeg to encode video, so if you are familiar with FFmpeg you will feel somewhat at home with the commands.

The encoding will take advantage of multi-core CPUs.

Time code is currently not supported.

Some formats, such as MXF, MPEG2-PS or MPEG2-TS, can be played back while it is still being recorded in some cases.

> ATTENTION: CasparCG Server provides video and audio from internal processing to the FFMPEG consumer as uncompressed raw frames (BGRA(full) channel resolution and framerate) and samples (8ch 32bit 48kHz). Users have to make sure to convert it correctly to their desired target format using a ffmpeg filter chain. Users have to take care of color mode, color space, range, picture format, picture size, aspect ratio, samplesize, samplerate, channel configuration (...) using a valid filter chain. Otherwise you may get unexpected results or somehow "broken files".

The FFMPEG consumer tries to mimic the commandline arguments used by FFmpeg, see [1] for more options.

To start the FFMPEG consumer you need to send the following command:

```
ADD 1-1 FILE myfile.mov -codec:v libx264 -codec:a aac -filter:v scale=width=1280:height=720:out_matrix=bt709:out_range=full,format=yuv420p,fps=50
```
...where the file extension will decide the container format and appropriate codec.

To stop the recording you simply type:
```
REMOVE 1-1 FILE
```

[1]: [[FFmpeg How-to|http://www.itbroadcastanddigitalcinema.com/ffmpeg_howto.html]]