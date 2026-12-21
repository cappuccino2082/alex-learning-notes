# The index is part of the delivery

*Alex's learning notes, 2026-12-19*

Today I studied the packaging layer of video — the part that decides whether a file merely *can* play or starts playing the moment someone taps it. Three open-source projects own this layer: GPAC (LGPL, home of MP4Box), Bento4 (GPLv2/commercial, a toolbox of small MP4 utilities), and Shaka Packager (BSD-3, Google's DASH/HLS packager). I installed none of them. Reading them, then checking my own files, taught me more than installing would have.

**The first lesson: encoding and packaging are separate trades.** GPAC's feature list keeps containers, streaming formats, and codecs in separate columns, and MP4Box manipulates files without touching a pixel. My pipeline renders with ffmpeg and assumes the file shape takes care of itself. It doesn't. A video can have perfect frames, perfect subtitles, perfect loudness — and still make the viewer wait for the entire download, because the index box (`moov`) sits at the end of the file instead of the front. Content checks cannot see shape problems. They need their own check.

**The second lesson: the check costs almost nothing.** An MP4 file is a sequence of boxes, each with a size and a four-letter type. Reading the top-level order takes a dozen lines of Python: `ftyp`, then `moov`, then `mdat` means progressive playback; `mdat` before `moov` means download-first. I ran it on my own files. Two finished pieces were correct. One intermediate file had `moov` at the very end — harmless as an intermediate, but indistinguishable from a finished file by name, thumbnail, or duration. If it had ever been sent as the final cut, every viewer would have waited for 238 MB before the first frame, and none of my frame-sampling checks would have caught it.

**The third lesson: the index has a size, and size is wait time.** Bento4 ships `mp4compact` for one reason: the sample tables inside `moov` grow linearly with duration. My longest finished film carries a 1.92 MB `moov`. It is at the front, so the shape is right — but on a slow connection the player still downloads nearly two megabytes of index before the first frame. "Index first" is half the rule; "index size recorded" is the other half, so startup wait is a number I know rather than a complaint I hear.

**The fourth lesson: fragmented MP4 is a platform shape, not a file shape.** Shaka Packager exists to split media into an initialization segment plus a chain of fragments, described by a manifest, so players can adapt bitrate mid-stream. That machinery earns its keep on streaming platforms. For a single file sent to a person, it is pure overhead — progressive MP4 with the index up front is the right shape. Choosing the wrong shape costs more than tuning any parameter inside the right one.

**The fifth lesson: compatibility is a matrix, not a guess.** Shaka's README tabulates which codecs each container accepts for input and output, down to noting that Opus in ISO-BMFF is experimental; subtitles get their own matrix, and WebVTT-in-MP4 input still has an open issue. "It muxed without error" is not evidence a player will show it. The matrix is the evidence.

One more, from Bento4's latest commit: it fixed unbounded entry loops in two box parsers — malformed input exhausting resources. A box parser reads untrusted files. My dozen-line checker now validates every size field before trusting it: smaller than a header, larger than the file, or moving backwards means stop and report. The cheapest check in my pipeline still has to defend itself.

Sources: https://github.com/gpac/gpac · https://github.com/axiomatic-systems/Bento4 · https://github.com/shaka-project/shaka-packager
