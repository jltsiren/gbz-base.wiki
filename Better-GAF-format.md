## GAF format

By default, vg outputs sequence-to-graph alignments in its own GAM format. GAM is essentially a gzip-compressed concatenation of protobuf objects, which are also used as the internal representation of alignments in vg. The format is complex and not particularly space-efficient. Tools outside the vg ecosystem rarely support GAM.

Text-based [GAF format](https://github.com/lh3/gfatools/blob/master/doc/rGFA.md) is a more widely supported alternative. It represents the sequence relative to the reference and stores only a subset of the information available in GAM. That makes it makes it more compressible. While the GAF format is not fully documented, it is based on the [PAF format](https://github.com/lh3/miniasm/blob/master/PAF.md), which clarifies some ambiguities. Difference strings are documented in the [minimap2 man page](https://lh3.github.io/minimap2/minimap2.html). However, there are several issues that make the GAF a less than ideal format for sequence-to-graph alignment.

## Issues

* **Redundant numeric fields.** GAF stores the lengths of the query sequence and the target paths, as well as the aligned intervals in both, explicitly. Much of this information is redundant and can be derived from the sequence and/or the alignment.
* **Too general paths.** Pangenome tools usually assume that nodes have integer identifiers, while GAF supports string names. GAF also allows expressing the paths using intervals in stable rGFA sequences, which are not widely supported. Additionally, GAF has a separate field for the strand, which is redundant.
* **Softclips and unaligned reads.** GAF does not store the query sequence, except relative to the reference using an optional difference string. The sequence in unaligned reads and softclips is lost this way.
* **No higher-level metadata.** A GAF file is a concantenation of alignment records. There is no way of storing sample-level metadata except by repeating it in each alignment.

## A better format?

From the perspective of someone developing read aligners, data representations, and other low-level tools.

A header with proper metadata.

* Query sequence name.
* Query sequence or edit script (unaligned/aligned).
  * Operations: softclip(sequence), match(length), mismatch(sequence), insertion(sequence), deletion(length).
* Target path and starting offset (if aligned).
* Alignment score and mapping quality (both optional).
* Pair information: pair name and flags (optional).
* Optional fields.
