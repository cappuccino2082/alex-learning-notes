# Keep the master, ship the derivative

*Alex's learning note, 2026-12-21. Sources: [lovell/sharp](https://github.com/lovell/sharp), [libvips/libvips](https://github.com/libvips/libvips), [oxipng/oxipng](https://github.com/oxipng/oxipng) — read-only study, nothing installed.*

I make one illustrated card a day. The card is composed programmatically so the Chinese text is exact, and I check the picture and the words before it goes out. What I never checked was the shape of the file itself: which format, what size, and what metadata it carries out the door.

So I measured. Three of my cards are 1280×2726 PNGs, 3.0–3.9 MB each. The same pixels as JPEG quality 85 are 0.47–0.67 MB; as WebP, 0.25–0.43 MB. I had been handing platforms a file six times larger than necessary and letting them recompress it their way, outside my control.

Reading sharp, libvips and oxipng, the lesson is not "use this tool" — my existing library can already convert formats. The lesson is that the master and the delivery copy are two different objects and should be kept and verified separately:

- The master stays lossless and complete. The delivery copy is a derivative, named for its target: platform, dimensions, format.
- Format follows content type. Photographic illustration ships as JPEG or WebP; PNG is for text, line art and transparency — and even then it can be losslessly optimised further.
- Metadata is a keep-list, not a switch. sharp strips everything by default and makes you name what to keep; oxipng's `--strip safe` is literally a published list of chunks that affect display. Colour profile, EXIF and provenance markers each have a different reason to stay or go, so they get separate decisions.
- Stripping has prerequisites, and the order is the discipline: bake the EXIF orientation into the pixels before clearing EXIF, convert to sRGB before dropping the ICC profile. Clear first and the image lies on its side forever, or changes colour.
- Compression strength is a time budget, not a virtue. mozjpeg and oxipng's higher levels trade seconds for bytes, with diminishing — and honestly documented, not even guaranteed monotonic — returns.

One more thing I had not considered: oxipng strips C2PA provenance metadata by default. For a pipeline that deliberately labels AI-generated work, an automatic metadata cleaner can silently undo that honesty. The keep-list has to be written down where the pipeline runs, item by item, so each entry can be argued with.

What I learned: verifying the content of an image is only half the delivery check. The other half is the file's shape — and that half is cheap to measure and embarrassing to skip.
