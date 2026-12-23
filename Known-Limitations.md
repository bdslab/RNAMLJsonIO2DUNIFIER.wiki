# Known Limitations
 
What the library does not do, or does with a rule that may change. Each row says what happens and what to do.
 
---
 
## Input
 
| Limitation | Effect | What to do |
|------------|--------|------------|
| One chain per document | This version handles structures with a single chain (PDB or mmCIF); support for several chains is planned for a future version. The tool output, with or without a reference, must describe one chain. With a reference, a pair that has a residue of another chain is discarded (for the tools that report the chain). An FR3D text file with more than one chain or model is rejected with a `ParseException` before the alignment. The JSON and RNAML documents describe one chain | A file with several chains can be split into one file per chain before it is annotated; call the method once for each chain, with the output of the tool for that chain (see [[Reference Sequence]]) |
| x3dna-DSSR: only the JSON, only the top-level `pairs` | Pairs inside `helices`, `stems` and similar sections are not read; the text output of DSSR is not supported | Use the JSON output of DSSR |
| RNApolis: no residue numbers, first strand only | The positions are the indices of the sequence; without a reference the JSON `authSeqId` is a copy of the position. A file with several strands gives only the first one. With a reference, the number of residues with coordinates must match the length of the sequence | Give one strand per file; see [[Numbering and Identifiers]] |
| Barnaba: no chain, skipped residues | `structure.authAsymId` is `null`; the residues that Barnaba skips (such as `GTP1`) are not in the sequence and not in the positions | Pass the chain with `authChainId` when you use a reference |
| FR3D JSON: no insertion codes | The JSON format of FR3D does not carry them. With a reference, the residue is looked up by its number, and the pair is discarded when the number exists in the reference only with a code or both without and with a code | Use the text format of FR3D, which carries them (see [[Reference Sequence]]) |
| FR3D text: families that are read | Only the 12 Leontis-Westhof families are read (see [[Supported Input Formats]]). EXTRARNAS leaves out the interactions whose label contains `n`, or is `cWB` or `cBW`; the filter of the library is stricter, so a label that EXTRARNAS keeps and that is not one of the 12 families is discarded by the library, with a `WARN` for the family. | |
| RNAview: no upper limit without a reference | Without a reference, a line with a very large residue number gives a structure and a BPSEQ with as many rows as that number (the number 999999 gives about a million rows). With a reference the pair is discarded by the alignment | Give a reference |
| RNAview: abbreviated chain | RNAview writes the chain in upper case (`V` for a chain `v`), so for RNAview the chain of a pair is compared with the reference chain ignoring the case. The rule that also accepts a chain that is the last part of the reference chain (`V` for `AV`) is inferred from one example (4V9D), not from a specification of RNAview | |
| Barnaba: compacted file without a residue map | This concerns only a PDB file that you renumber yourself before running Barnaba, and whose output has no `# residue-map` line: the index of each residue is read as its author number. When the indexes are not the author numbers of the reference, the pairs are not discarded: every residue whose index is not its author number is put at the position of the residue that has that author number. For the sample of 5LZA chain `v`, from the insertion code 17A on every compacted index is one more than the author number: 33 of its 37 pairs are at a different position than with the map, and the BPSEQ has 52 rows with a different partner out of 77. The only signal is a `WARN` for each side of a pair whose letter and reference letter, both A, C, G or U, differ (35 for that file). A pair whose index is not an author number of the reference is discarded. The output of Barnaba for the original PDB file (not renumbered) does not have this problem: see the next row | Keep the `# residue-map` lines of the file, or run Barnaba on the PDB file as it is |
| Barnaba: PDB file not renumbered | The output has the author numbers and no `# residue-map` line, and it is read as it is. Barnaba does not report insertion codes: with a reference, a pair that has a residue whose number exists in the reference also with an insertion code is discarded, with a `WARN`. For 1FJG chain A, 920 pairs are read, 903 are kept and 17 are discarded for this reason. For 4PLX chain B (38 pairs) and 5LZA chain `v` (37 pairs) no pair is discarded, and the BPSEQ and the extended BPSEQ are equal to those obtained from the compacted file with the map | Use the compacted file with the map when the structure has insertion codes || Barnaba: compacted file without a residue map | This concerns only a PDB file that you renumber yourself before running Barnaba, and whose output has no `# residue-map` line: the index of each residue is read as its author number. When the indexes are not the author numbers of the reference, the pairs are not discarded: every residue whose index is not its author number is put at the position of the residue that has that author number. For the sample of 5LZA chain `v`, from the insertion code 17A on every compacted index is one more than the author number: 33 of its 37 pairs are at a different position than with the map, and the BPSEQ has 52 rows with a different partner out of 77. The only signal is a `WARN` for each side of a pair whose letter and reference letter, both A, C, G or U, differ (35 for that file). A pair whose index is not an author number of the reference is discarded. The output of Barnaba for the original PDB file (not renumbered) does not have this problem: see the next row | Keep the `# residue-map` lines of the file, or run Barnaba on the PDB file as it is |
| bpnet: the serial number | The serial number of a residue (the first number of its line) is taken as its position, and it is assumed to be the order in which the residues are listed in the file. It is so in all the sample files; it is not verified on other files | |
| Insertion codes in pairs | The alignment of the pairs that touch a residue with an insertion code is checked on real files only for 1FJG chain A: in the sample files of 5LZA chain `v`, no pair touches the residue 17A | |
| Auto-detection reads 4 096 bytes | A file whose signature is after the first 4 096 bytes is not recognised (`IllegalArgumentException`) | Give the `ToolType` explicitly |
 
## Reference structure
 
| Limitation | Effect | What to do |
|------------|--------|------------|
| PDB file as a reference | No full sequence: the positions are the ordinal among the residues with atoms, so there are no unmodelled residues, `labelSeqId` and `labelAsymId` are `null` and modified nucleotides have the letter `N`. A residue counts as a nucleotide when BioJava classifies it as one or when it is a `HETATM` residue with the atom `C1'` (provisional rule) | Prefer an mmCIF file |
| mmCIF chain without `_entity_poly_seq` | Treated as a PDB file, with a `WARN`; `labelAsymId` is filled, `labelSeqId` is `null` | |
| The letter of a modified nucleotide | For an mmCIF chain with the full sequence, the letter is the one of the canonical sequence of the entity at the position, if it is exactly A, C, G or U; otherwise the parent of `_pdbx_struct_mod_residue`, if it is exactly A, C, G or U; otherwise `N`. A chain without the full sequence uses only the parent, and a PDB file has neither: the letter is `N`. The letter is never deduced from the name | |
| The network | The methods `process`, `processToFile` and `parse` with a PDB ID download the file from RCSB and fail with an `IOException` without network | Download the file and use `processLocal`, `processToFileLocal`, or give a `CifDownloader` (see [[Examples]]) |
| BioJava | It writes hundreds of `DEBUG` lines per chain without a `logback.xml`, and its provider setting is global to the JVM during the reading of a reference | See [[Logging]] and [[Migration Guide]] |
 
## Output
 
| Limitation | Effect | What to do |
|------------|--------|------------|
| Canonical BPSEQ | Only `cWW` is canonical, and each position has one partner. The pairs are stably sorted by the position of their first residue and the first pair that uses no position already used is kept; the others are discarded with a `WARN`, whatever their classification (in RNAview 1FJG the pair of the residue 272 that is kept is the one annotated `W/W cis` with a single hydrogen bond, and the discarded one is annotated `+/+ cis`) | Use the extended BPSEQ or the JSON to see all the pairs |
| Stackings | Not in BPSEQ and extended BPSEQ | Use the JSON or the RNAML (only RNAview, mc-annotate and Barnaba report stackings) |
| Base triples | Only in the JSON; they are derived from the pairs, not reported by the tools | |
| RNAML | No base triples, no author numbers and no insertion codes, no chains, no Saenger classification, no stacking topology; no marker for residues without coordinates. It has not been validated with an external DTD validator | Use the JSON for this information (see [[RNAML Export]]) |
| JSON `sequence` | `null` when the tool gives no sequence and there is no reference (FR3D, RNAview, x3dna-DSSR) | Use a reference |
 
---
 
## See also
 
[[FAQ]] · [[Troubleshooting]] · [[Reference Sequence]]
 
---
 
← [[Home]]