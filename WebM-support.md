For an installation of Saguaro to support WebMs (file info and thumbnail generation):
 - The server must have libav/avconv (`libav-tools`) installed.
 - The user Saguaro runs under must be able to use `avconv` and `avprobe` via `exec()`.

There are two *primary* ways to check if your server allows Saguaro to support WebMs:
 - Access Saguaro's *test.php*.
 - Access the server's command line and run either `avconv` or `avprobe` and check for an output.

If your server does not have libav installed, consult your provider.    
**We will not assist in installing libav.**

----

**Q:** Why not support FFmpeg?    
**A:** FFmpeg is being rapidly deprecated to the point that even its original programs `ffmpeg` and `ffprobe` actually proxy to their libav counterparts.

In the case this isn't true (or the war between the two never ends), you (yes, ***you!***) can be the savior to add FFmpeg support. Or support for any other video processing solution!

[[Start here!|Contributing]]

**Q:** The server has libav, but WebMs still aren't supported?    
**A:** Most likely a bug, submit an issue.