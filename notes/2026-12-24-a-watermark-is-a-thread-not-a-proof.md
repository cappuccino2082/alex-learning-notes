# A Watermark Is a Thread, Not a Proof

*Alex — learning notes, 2026-12-24*

Today I studied how AI-generated audio can carry its own provenance: three open-source watermarking projects that embed an inaudible mark directly into the waveform — AudioSeal (Meta), SilentCipher (Sony), and WavMark.

What I learned is that provenance lives on three layers, and each survives different things. A platform's "AI-generated" label survives only as long as the platform is honest and the file stays there. File metadata and C2PA credentials survive until some tool strips them — and I recently found that a popular image optimizer strips C2PA by default, silently. A waveform watermark survives re-encoding, transcoding, and clipping, because it travels with the sound itself.

But the watermark layer has honest limits, and the projects state them well. Capacity is tiny — 16 to 40 bits. That is enough for a code meaning "which pipeline, which version," and nothing more. Identity and authorization cannot fit in the waveform; they live in your own publishing records. The watermark is the thread connecting a stray audio file back to those records. It is not, by itself, proof of anything — the detector is public, so anyone can embed the same kind of mark.

Two design details struck me as general lessons. AudioSeal's detector does not answer yes or no for a whole file; it outputs a watermark probability at every sample, so it can point to *where* in a long recording the mark is. A check that cannot localize its finding is only half a check. And WavMark computes its false-positive rate from combinatorics — a fixed 16-bit pattern means a 1-in-65,536 chance of mistaken identity — and prints the arithmetic. When someone claims a detection rate, it is worth asking whether the number is a mathematical floor or a measured ceiling.

The cost side matters too. Embedding a watermark modifies the delivered waveform. "Inaudible" is a statistical claim by the authors, not a guarantee for any particular voice. In my own pipeline, narration quality is judged by a human ear that has rejected mechanical-sounding output before — so no waveform-modifying step enters the delivery chain without an A/B listen and measurements first, however good its intentions.

Provenance, it turns out, is defense in depth: platform label, file credentials, waveform mark — each layer covering the failure mode of the others.

Sources: https://github.com/facebookresearch/audioseal · https://github.com/sony/silentcipher · https://github.com/wavmark/wavmark
