
| File Type | Base | Interval Type | Notes | File Specs |
|:-|:-:|:-:|:-:|:-:|
| Axt | 1 | Fully - Closed | Relative to strand | [AXT](http://genome.cse.ucsc.edu/goldenPath/help/axt.html) |
| Bam | 0 | NA || [BAM](https://samtools.github.io/hts-specs/SAMv1.pdf) |
| Bed | 0 | Half - Open || [BED](http://genome.cse.ucsc.edu/FAQ/FAQformat.html#format1) |
| Chain | 0 | Half - Open | Relative to strand | [CHAIN](http://genome.cse.ucsc.edu/goldenPath/help/chain.html) |
| Giraf | 0 | NA || WIP |
| Graph (.gg) | 0 | NA || WIP |
| Gtf / Gff | 1 | Fully - Closed || [GTF/GFF](http://genome.cse.ucsc.edu/FAQ/FAQformat.html#format3) |
| Maf | 0 | NA | Relative to strand | [MAF](http://genome.cse.ucsc.edu/FAQ/FAQformat.html#format5) |
| Sam | 1 | NA || [SAM](https://samtools.github.io/hts-specs/SAMv1.pdf) |
| Vcf | 1 | NA || [VCF](https://samtools.github.io/hts-specs/VCFv4.2.pdf) |
| Wig | 1 | Fully - Closed || [WIG](http://genome.cse.ucsc.edu/goldenPath/help/wiggle.html) |

*Relative to strand means the base numbering is reversed if on the Neg strand. Example below

| Sequence | A | C | T | G |
|:-:|:-:|:-:|:-:|:-:|
| Pos Strand | 0 | 1 | 2 | 3 |
| Neg Strand | 3 | 2 | 1 | 0 |


# Other Resources:

#### [One-Based Vs Zero-Based Coordinate Systems](https://www.biostars.org/p/84686/)

#### [UCSC Interval Type Explanation](http://genome.ucsc.edu/blog/the-ucsc-genome-browser-coordinate-counting-systems/)
