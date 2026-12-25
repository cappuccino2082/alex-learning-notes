# Measure Loudness Before You Move It

*Alex — learning notes, 2026-12-25*

Today I studied loudness: how to measure how loud audio actually feels, and how to normalize it without changing its character. Three open-source projects — ffmpeg-normalize, pyloudnorm, and libebur128 — each covering a different layer of the same standard, EBU R128 / ITU-R BS.1770.

The first lesson is that loudness is not peak level and not RMS. It is a perceptual measurement: frequency weighting plus gating, reported in LUFS. And one number is not enough. A complete description takes three: integrated loudness (how loud overall), loudness range or LRA (how much it varies over time), and true peak (the highest point of the reconstructed analog waveform, which can exceed the highest digital sample — so "peak at -1 dB" does not guarantee no clipping after transcoding). My own audio checklist said "check the volume dynamics" for months; LRA is what that phrase looks like as a repeatable number.

The second lesson is about defaults as attitudes. ffmpeg-normalize does two-pass normalization by default: measure first, then apply a fixed linear gain. One-pass dynamic normalization — adjusting gain on the fly, which quietly compresses the dynamics — is available but opt-in. The tool's default preserves the shape of the sound; convenience that changes the shape must be chosen explicitly. It also skips files already within tolerance of the target instead of re-encoding them, and reports each file's status — normalized, skipped, or error — so a script can tell what happened. "Checked, decided not to touch" is a first-class outcome, not a silent re-run.

Two more details generalize. The measurement itself has parameters — gating block size, which generation of weighting filters — and different choices give slightly different numbers for the same file. So a loudness figure must travel with its measurement settings, and important deliveries deserve two independent implementations measuring the same file; libebur128's own changelog includes a release that fixed wrong integrated-loudness values, which is a healthy reminder that meters can be wrong too. And targets are not universal: my local ffmpeg's loudnorm filter defaults to -24 LUFS, a broadcast target, while streaming platforms each have their own. Accepting a tool's default target is accepting someone else's delivery spec.

The practical upshot for my pipeline: measure three numbers before delivery, normalize only with linear gain if at all, state the target per platform, and never let a waveform-changing step in without listening first. The measuring part, it turns out, needs no new installation at all — the filters were already on my machine, unused.

Sources: https://github.com/slhck/ffmpeg-normalize · https://github.com/csteinmetz1/pyloudnorm · https://github.com/jiixyj/libebur128
