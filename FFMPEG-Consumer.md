The FFMPEG consumer records a CasparCG Server channel to a local disk. It uses FFmpeg to encode video, so if you are familiar with FFmpeg you will feel somewhat at home with the commands.

The encoding will take advantage of multi-core CPUs.

Time code is currently not supported.

Some formats, such as MXF, MPEG2-PS or MPEG2-TS, can be played back while it is still being recorded in some cases.

> ATTENTION: CasparCG Server provides video and audio from internal processing to the FFMPEG consumer as uncompressed raw frames (BGRA(full) channel resolution and framerate) and samples (8ch 32bit 48kHz). Users have to make shure to convert it correctly to their desired target format using a ffmpeg filter chain. Users have to take care of color mode, color space, range, picture format, picture size, aspect ratio, samplesize, samplerate, channel configuration (...) using a valid filter chain. Otherwise you may get unexpected results or somehow "broken files".

Changing -r (rate) during recording will not enable slow motion playback, it will just enable transcoding, e.g. 50p to 25p.

To start the disk consumer you need to send the following command:

```
ADD 1-1 FILE myfile.mov
```
...where the file extension will decide the container format and appropriate codec.

To stop the recording you simply type:
```
REMOVE 1-1 FILE
```
The default, and recommended format is a MOV-wrapped H.264 which uses the highly optimized libx264 encoder. You can of course also choose what codec to encode to. The disc consumer tries to mimic the commandline arguments used by FFmpeg, see [1] for more options.

Some of the available options are:
```
-f // container format
-vcodec // vicdeo codec
-pix_fmt // pixel_format
-r // video framerate
-s // size
-b // video bitrate
-acodec // audio codec
-ar // audio samplerate
-ab // audio bitrate
-ac // audio channels
```
```
SEPARATE_KEY // causes a separate file to be recorded with the _A suffix added
             // containing only the alpha channel of the output.
```
For DNxHD, ProRes, DV and H.264 codecs we have already provided high quality default parameters. Though you can of course also specify other codecs (see the -vcodec option in ffmpeg), and the corresponding options (see the FFmpeg documentation [2]):
```
ADD 1 FILE myfile.mov -vcodec dnxhd
ADD 1 FILE myfile.mov -vcodec prores
ADD 1 FILE myfile.mov -vcodec dvvideo
ADD 1 FILE myfile.mov -vcodec libx264 [-preset ultrafast -tune fastdecode -crf 5]
```
# Recording Video Codec Examples
To record the input from a DeckLink video input, start playing the DeckLink on the channel, and then ingest the channel:

```
PLAY 1-1 DECKLINK DEVICE 1
ADD 1 FILE foo.mov
```
To record the raw video without any compression (around 5 GB/min. of 1080i50 video):
```
ADD 1 FILE foo.avi -vcodec rawvideo
```
Recording the video with ffvhuff compression (around 2.5 GB/min. of 1080i50 video.) This video file can be played back by CasparCG Server and VLC while it is still being recorded.

```
ADD 1 FILE foo.avi -vcodec ffvhuff
```
Recording two separate files foo.mov and foo_a.mov complementing each other (one contains fill and the other key) frame by frame:

```
ADD 1 FILE foo.mov SEPARATE_KEY
```

[1]: [[FFmpeg How-to|http://www.itbroadcastanddigitalcinema.com/ffmpeg_howto.html]]
[2]: [[ProRes support in FFmpeg|http://transcoding.wordpress.com/2012/01/29/prores-ffmpeg/]]