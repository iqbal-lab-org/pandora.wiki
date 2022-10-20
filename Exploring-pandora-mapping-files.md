For every sample `pandora` maps reads to, it will create all these files in the sample directory. Each file is described here.

# SAM (`<sample>.filtered.sam`)

This is a standard file format, and its specification can be found [here](https://samtools.github.io/hts-specs/SAMv1.pdf). Each extra SAM fields are explained in the header, so this explanation will be omitted here. Some particularities that `pandora` assumes when creating the SAM file:

1. The reference length (in @SQ header lines) and the `POS` field refer to the string representation of the PRGs;
2. The only flags `pandora` might set are: 1) `0x4`: segment unmapped; 2) `0x10`: `SEQ` being reverse complemented. If `0x10` is set, then not only `SEQ` is reverse complemented, but also the left and right flanks (`LF` and `RF` fields) are reverse complemented and swapped;
3. The `CIGAR` string is composed only hard-clipping (`H`), sequence match (`=`) or sequence mismatches (`X`) operations. All read bases before the first hit and after the last hit in the mapping are hard-clipped. Read bases covered by a hit are assigned `=`, otherwise `X`.

This is an excerpt of a `pandora` SAM file:

```
@SQ	SN:GC00006032	LN:312
@SQ	SN:GC00010897	LN:491
@PG	ID:pandora	PN:pandora	VN:0.9.2	CL: ../cmake-build-debug-coverage/pandora compare --keep-extra-debugging-files --threads 1 --genotype -o out/output_toy_example_no_denovo out/prgs/pangenome.prg.fa reads/read_index.tsv 
@CO	The reference length (in @SQ header lines) and the POS field refer to the string representation of the PRGs
@CO	LF: left flank sequence, the sequence before the first mapped kmer, soft-clipped, max 30 bps
@CO	RF: right flank sequence, the sequence after the last mapped kmer, soft-clipped, max 30 bps
@CO	MP: number of minimizer matches on the plus strand
@CO	MM: number of minimizer matches on the minus strand
@CO	PP: Prg Paths of the cluster of hits: the PRG path of each hit in considered cluster of hits
@CO	NM: Total number of mismatches in the quasi-alignment
@CO	AS: Alignment score (number of matches)
@CO	nn: Number of ambiguous bases in the quasi-alignment
@CO	cm: Number of minimizers in the quasi-alignment
simulated_read_0	0	GC00010897	343	255	5H92=3H	*	0	0	TGGCACGGCATGGGGGAGGTCGGCAAGGCCTTGCGCAAGGCTGGTCACGCGAAGCCCAAGGCGGTCAGAAAGGGCAAGCCGGTCGATCCGGC	*	LF:Z:CGATC	RF:Z:TGA	MP:i:12	MM:i:0	PP:Z:1{[343, 358)}->3{[347, 360)[369, 370)[374, 375)}->3{[353, 360)[369, 370)[374, 381)}->1{[376, 391)}->1{[379, 394)}->1{[391, 406)}->1{[399, 414)}->1{[407, 422)}->1{[410, 425)}->1{[415, 430)}->1{[426, 441)}->1{[433, 448)}->	NM:i:0	AS:i:92	nn:i:92	cm:i:12
simulated_read_1	0	GC00006032	161	255	11H86=3H	*	0	0	TGGCTAATCACCACATTGGCATTTATGGAGCACATCACAATATTTCAATACCATTAAAGCACTGCACCAAAATGAAACACTGCGAC	*	LF:Z:TTCCGCCTCCC	RF:Z:ATT	MP:i:10	MM:i:0	PP:Z:3{[161, 169)[172, 173)[180, 186)}->2{[172, 173)[180, 194)}->1{[186, 201)}->1{[200, 215)}->1{[214, 229)}->1{[218, 233)}->1{[222, 237)}->3{[229, 237)[240, 241)[249, 255)}->1{[250, 265)}->2{[253, 267)[271, 272)}->	NM:i:0	AS:i:86	nn:i:86	cm:i:10
simulated_read_2	16	GC00006032	93	255	8H79=13H	*	0	0	AAGCGCGTTGATATTTTTAATTATTAACAAGCAACATCATGCTAATACAGACATACAAGGAGATCATCTCTCTTTGCCT	*	LF:Z:CCCGCGCTTATAT	RF:Z:GTTTTTTA	MP:i:0	MM:i:11	PP:Z:1{[93, 108)}->1{[86, 101)}->1{[82, 97)}->1{[79, 94)}->1{[67, 82)}->1{[66, 81)}->1{[61, 76)}->1{[58, 73)}->1{[52, 67)}->1{[43, 58)}->1{[29, 44)}->	NM:i:0	AS:i:79	nn:i:79	cm:i:11
simulated_read_3	16	GC00006032	200	255	5H90=5H	*	0	0	CCTGTTTTTTATTATTTCAGGAGTGTAAACACATTTTCCGCCTCCCTGGCTAATCACCACATTGGCATTTATGGAGCACATCACAATATT	*	LF:Z:CTTTG	RF:Z:TCAAT	MP:i:0	MM:i:11	PP:Z:1{[200, 215)}->1{[186, 201)}->2{[172, 173)[180, 194)}->3{[161, 169)[172, 173)[180, 186)}->3{[158, 169)[172, 173)[180, 183)}->3{[144, 145)[152, 153)[156, 169)}->3{[137, 145)[152, 153)[156, 162)}->1{[129, 144)}->1{[125, 140)}->1{[115, 130)}->1{[105, 120)}->	NM:i:0	AS:i:90	nn:i:90	cm:i:11
```
