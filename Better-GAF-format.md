## GAF format

By default, vg outputs sequence-to-graph alignments in its own GAM format. GAM is essentially a gzip-compressed concatenation of protobuf objects, which are also used as the internal representation of alignments in vg. The format is complex and not particularly space-efficient. Tools outside the vg ecosystem rarely support GAM.

Text-based [GAF format](https://github.com/lh3/gfatools/blob/master/doc/rGFA.md) is a more widely used alternative. It represents the sequence relative to the reference and stores only a subset of the information available in GAM. That makes it makes it more compressible. While the GAF format is not fully documented, it is based on the [PAF format](https://github.com/lh3/miniasm/blob/master/PAF.md), which clarifies some ambiguities. Difference strings are documented in the [minimap2 man page](https://lh3.github.io/minimap2/minimap2.html). However, there are several issues that make the GAF a less than ideal format for sequence-to-graph alignment.

## Issues

* **Redundant numeric fields.** GAF stores the lengths of the query sequence and the target path, as well as the aligned intervals in both, explicitly. Much of this information is redundant and can be derived from the sequence and/or the alignment.
* **Too general paths.** Pangenome tools usually assume that nodes have integer identifiers, while GAF supports string names. GAF also allows expressing the paths using intervals in stable rGFA sequences, which are not widely supported. Additionally, GAF has a separate field for the strand, which is redundant.
* **Softclips and unaligned reads.** GAF does not store the query sequence, except relative to the reference using an optional difference string. The sequence in unaligned reads and softclips is lost this way.
* **No higher-level metadata.** A GAF file is a concantenation of alignment records. There is no way of storing sample-level metadata except by repeating it in each alignment.

## A better format?

These thoughts are written from the perspective of someone who develops tools reading, writing, and storing sequence-to-graph alignments but does not actually use such tools. First, there needs to be some sample-level / file-level metadata stored in the header. But that is something people using the tools are more qualified to talk about. Each alignment record should have a limited number of mandatory non-redundant fields. Mandatory information should be sufficient for reconstructing the sequence.

### Header information

* Reference graph(s).
  * Name and/or unique identifier (hash?) of the graph the reads were aligned to.
  * Also mention any parent graphs that are compatible with the alignment.
  * For example, frequency-filtered and personalized graphs are subgraphs of the clipped (default) Minigraph–Cactus graph.

### Core fields

* Query sequence name.
  * With something to disambiguate if the read shares the name with its pair?
* Target path and starting offset (if aligned).
  * Path must be represented using oriented nodes with integer identifiers.
* Edit script.
  * Operations: unaligned(sequence), match(length), mismatch(sequence), insertion(sequence), deletion(length).
  * Do we need other operations?
  * Softclips are represented using unaligned sequence.
* Alignment score and mapping quality (both optional).
* Quality string (optional).
* Pair information (optional).
  * Name of the pair.
  * Binary flags: is this read properly paired and is the other fragment next or previous.
  * We may want to extend this to support multiple fragments.

### Optional fields

* Fragment index for clipped alignments.
  * Intended use case: the alignment was clipped, because the current subgraph does not contain the entire target path.
* Alignment index for multi-mapped reads.

## Continue using GAF?

We could also commit to using a special [vg flavor of GAF](https://github.com/jltsiren/gbz-base/blob/main/GAF.md).

### Header lines

We can start header lines with character `@`, as we are unlikely to see it in read names due to SAM specification.

### General requirements

* Target path must be specified using oriented nodes with positive integer identifiers or be absent (`*`).
  * Node identifier `0` cannot be used, as it is reserved for technical purposes.
* A difference string must be present.

### Full alignments and unaligned reads

* The difference string must cover the entire query sequence.
* Query start must be 0 and query end must be equal to query sequence length.
* Unaligned sequence is represented as insertions.

### Partial alignments

* Fragment index (starting from 1) may be stored as optional field `fi:i`.
