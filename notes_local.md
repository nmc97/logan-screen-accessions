# 

```  bash
# format the proteins
time spaln -W -KA refs/PirA_PirB_aa_refs.fasta 

# format the genome - genes present
time spaln -W -KP fasta_files/ST003-C092.fna    
# run
time spaln -Q7 -O1 -d fasta_files/ST003-C092.fna refs/PirA_PirB_aa_refs.fasta

# format the genome - genes absent
time spaln -W -KP fasta_files/W019-C029.fna    
# run
time spaln -Q7 -O1 -d fasta_files/W019-C029.fna refs/PirA_PirB_aa_refs.fasta
```

# Output: 
``` bash
(spaln) [mrc25pgu@compute079(hali) belize]$ time spaln -W -KA refs/PirA_PirB_aa_refs.fasta

real    0m0.007s
user    0m0.000s
sys     0m0.003s
(spaln) [mrc25pgu@compute079(hali) belize]$ time spaln -W -KP fasta_files/ST003-C092.fna

real    0m0.003s
user    0m0.000s
sys     0m0.002s
(spaln) [mrc25pgu@compute079(hali) belize]$ time spaln -Q7 -O1 -d fasta_files/ST003-C092.fna refs/PirA_PirB_aa_refs.fasta

<contig00018 [1:3072]  ( 33792 - 30721 ) - >PirA_pVA1051 [1:111]  ( 1 - 111 )
;C complement(join(31778..32113))
PAM = 150, BIAS = 0.0, u = 2.0, v = 9.0
Score = 704.5 (595.4), 111.0 (=), 0.0 (#), 0.0 (g), 0.0 (u), (100.00 %)
ALIGNMENT   1 / 1

          M  J  N  N  I  K  H  E  T  D  Y  S  H  D  W  T  V  E  P  N
   32113 ATGAGTAACAATATAAAACATGAAACTGACTATTCTCACGATTGGACTGTCGAACCAAAC| contig00018
       1  M  S  N  N  I  K  H  E  T  D  Y  S  H  D  W  T  V  E  P  N | PirA_pVA1051

          G  G  V  T  E  V  D  J  K  H  T  P  I  I  P  E  V  G  R  J
   32053 GGAGGCGTCACAGAAGTAGACAGCAAACATACACCTATCATCCCGGAAGTCGGTCGTAGT| contig00018
      21  G  G  V  T  E  V  D  S  K  H  T  P  I  I  P  E  V  G  R  S | PirA_pVA1051

          V  D  I  E  N  T  G  R  G  E  L  T  I  Q  Y  Q  W  G  A  P
   31993 GTAGACATTGAGAATACGGGACGTGGGGAGCTTACCATTCAATACCAATGGGGTGCGCCA| contig00018
      41  V  D  I  E  N  T  G  R  G  E  L  T  I  Q  Y  Q  W  G  A  P | PirA_pVA1051

          F  M  A  G  G  W  K  V  A  K  S  H  V  V  Q  R  D  E  T  Y
   31933 TTTATGGCTGGCGGCTGGAAAGTGGCTAAATCACATGTGGTACAACGTGATGAAACTTAC| contig00018
      61  F  M  A  G  G  W  K  V  A  K  S  H  V  V  Q  R  D  E  T  Y | PirA_pVA1051

          H  L  Q  R  P  D  N  A  F  Y  H  Q  R  I  V  V  I  N  N  G
   31873 CATTTACAACGCCCTGATAATGCATTCTATCATCAGCGTATTGTTGTAATTAACAATGGC| contig00018
      81  H  L  Q  R  P  D  N  A  F  Y  H  Q  R  I  V  V  I  N  N  G | PirA_pVA1051

          A  J  R  G  F  C  T  I  Y  Y  H  O
   31813 GCTAGTCGTGGTTTCTGTACAATCTATTACCACTAA                        | contig00018
     101  A  S  R  G  F  C  T  I  Y  Y  H  -                         | PirA_pVA1051



<contig00018 [1:9216]  ( 33792 - 24577 ) - >PirB_pVA1050 [1:438]  ( 1 - 438 )
;C complement(join(30449..31765))
PAM = 150, BIAS = 0.0, u = 2.0, v = 9.0
Score = 2436.7 (2298.4), 437.0 (=), 1.0 (#), 0.0 (g), 0.0 (u), (99.77 %)
ALIGNMENT   1 / 1

          M  T  N  E  Y  V  V  T  M  S  S  L  T  E  F  N  P  N  N  A
   31765 ATGACTAACGAATACGTTGTAACAATGTCATCTTTGACGGAATTTAACCCTAACAATGCT| contig00018
       1  M  T  N  E  Y  V  V  T  M  S  S  L  T  E  F  N  P  N  N  A | PirB_pVA1050

          R  K  J  Y  L  F  D  N  Y  E  V  D  P  N  Y  A  F  K  A  M
   31705 CGTAAAAGTTATTTATTTGATAACTATGAAGTTGATCCTAACTATGCTTTCAAAGCAATG| contig00018
      21  R  K  S  Y  L  F  D  N  Y  E  V  D  P  N  Y  A  F  K  A  M | PirB_pVA1050

          V  S  F  G  L  S  N  I  P  Y  A  G  G  F  L  S  T  L  W  N
   31645 GTTTCATTTGGTCTTTCAAATATTCCTTACGCGGGTGGTTTTTTATCAACGTTATGGAAT| contig00018
      41  V  S  F  G  L  S  N  I  P  Y  A  G  G  F  L  S  T  L  W  N | PirB_pVA1050

          I  F  W  P  N  T  P  N  E  P  D  I  E  N  I  W  E  Q  L  R
   31585 ATCTTTTGGCCAAATACGCCAAATGAGCCAGATATTGAAAACATTTGGGAACAATTACGT| contig00018
      61  I  F  W  P  N  T  P  N  E  P  D  I  E  N  I  W  E  Q  L  R | PirB_pVA1050

          D  R  I  Q  D  L  V  D  E  S  I  I  D  A  I  N  G  I  L  D
   31525 GACAGAATCCAAGATTTAGTAGATGAATCGATTATAGATGCCATCAATGGAATATTGGAT| contig00018
      81  D  R  I  Q  D  L  V  D  E  S  I  I  D  A  I  N  G  I  L  D | PirB_pVA1050

          J  K  I  K  E  T  R  D  K  I  Q  D  I  N  E  T  I  E  N  F
   31465 AGCAAAATCAAAGAGACACGCGATAAAATTCAAGACATTAATGAGACTATCGAAAACTTC| contig00018
     101  S  K  I  K  E  T  R  D  K  I  Q  D  I  N  E  T  I  E  N  F | PirB_pVA1050

          G  Y  A  A  A  K  D  D  Y  I  G  L  V  T  H  Y  L  I  G  L
   31405 GGTTATGCTGCGGCAAAAGATGATTACATTGGTTTAGTTACTCATTACTTGATTGGACTT| contig00018
     121  G  Y  A  A  A  K  D  D  Y  I  G  L  V  T  H  Y  L  I  G  L | PirB_pVA1050

          E  E  N  F  K  R  E  L  D  G  D  E  W  L  G  Y  A  I  L  P
   31345 GAAGAGAACTTTAAGCGCGAGCTAGACGGTGATGAATGGCTTGGTTATGCGATATTGCCT| contig00018
     141  E  E  N  F  K  R  E  L  D  G  D  E  W  L  G  Y  A  I  L  P | PirB_pVA1050

          L  L  A  T  T  V  J  L  Q  I  T  Y  M  A  C  G  L  D  Y  K
   31285 CTATTAGCAACAACTGTAAGTCTTCAAATTACTTACATGGCTTGTGGTCTGGATTATAAG| contig00018
     161  L  L  A  T  T  V  S  L  Q  I  T  Y  M  A  C  G  L  D  Y  K | PirB_pVA1050

          D  E  F  G  F  T  D  S  D  V  H  K  L  T  R  N  I  D  K  L
   31225 GATGAATTCGGTTTCACCGATTCTGATGTGCATAAGCTAACACGTAATATTGATAAGCTT| contig00018
     181  D  E  F  G  F  T  D  S  D  V  H  K  L  T  R  N  I  D  K  L | PirB_pVA1050

          Y  D  D  V  S  S  Y  I  T  E  L  A  A  W  A  D  N  D  S  Y
   31165 TATGATGATGTATCGTCTTACATTACAGAACTCGCTGCGTGGGCTGATAACGACTCTTAC| contig00018
     201  Y  D  D  V  S  S  Y  I  T  E  L  A  A  W  A  D  N  D  S  Y | PirB_pVA1050

          N  N  A  N  Q  D  N  V  Y  D  E  V  M  G  A  R  J  W  C  T
   31105 AATAATGCAAACCAAGATAACGTGTATGATGAAGTGATGGGTGCTCGTAGTTGGTGTACG| contig00018
     221  N  N  A  N  Q  D  N  V  Y  D  E  V  M  G  A  R  S  W  C  T | PirB_pVA1050

          V  H  G  F  E  H  M  L  I  W  Q  K  I  K  E  L  K  K  V  D
   31045 GTTCACGGCTTTGAACATATGCTTATTTGGCAAAAAATCAAAGAGTTGAAAAAAGTTGAT| contig00018
     241  V  H  G  F  E  H  M  L  I  W  Q  K  I  K  E  L  K  K  V  D | PirB_pVA1050

          V  F  V  H  J  N  L  I  S  Y  S  P  A  V  G  F  P  J  G  N
   30985 GTGTTTGTTCACAGTAATTTAATTTCATATTCACCTGCTGTTGGTTTTCCTAGTGGTAAT| contig00018
     261  V  F  V  H  S  N  L  I  S  Y  S  P  A  V  G  F  P  S  G  N | PirB_pVA1050

          F  N  Y  I  A  T  G  T  E  D  E  I  P  Q  P  L  K  P  N  M
   30925 TTCAACTATATTGCTACAGGTACGGAAGATGAAATACCTCAACCATTAAAACCAAATATG| contig00018
     281  F  N  Y  I  A  T  G  T  E  D  E  I  P  Q  P  L  K  P  N  M | PirB_pVA1050

          F  G  E  R  R  N  R  I  V  K  I  E  S  W  N  J  I  E  I  H
   30865 TTTGGGGAACGTCGAAATCGTATTGTAAAAATTGAATCATGGAACAGTATTGAAATACAT| contig00018
     301  F  G  E  R  R  N  R  I  V  K  I  E  S  W  N  S  I  E  I  H | PirB_pVA1050

          Y  Y  N  R  V  G  R  L  K  L  T  Y  E  N  G  E  V  V  E  L
   30805 TATTACAATCGCGTAGGTCGACTTAAACTAACTTATGAAAATGGGGAAGTGGTAGAACTA| contig00018
     321  Y  Y  N  R  V  G  R  L  K  L  T  Y  E  N  G  E  V  V  E  L | PirB_pVA1050

          G  K  A  H  E  Y  D  E  H  Y  Q  S  I  E  L  N  G  A  Y  I
   30745 GGCAAGGCTCATGAATATGACGAGCATTACCAATCTATTGAGTTAAACGGCGCTTACATT| contig00018
     341  G  K  A  H  K  Y  D  E  H  Y  Q  S  I  E  L  N  G  A  Y  I | PirB_pVA1050

          K  Y  V  D  V  I  A  N  G  P  E  A  I  D  R  I  V  F  H  F
   30685 AAATATGTTGATGTTATTGCCAATGGACCTGAAGCAATTGATCGAATCGTATTTCATTTT| contig00018
     361  K  Y  V  D  V  I  A  N  G  P  E  A  I  D  R  I  V  F  H  F | PirB_pVA1050

          S  D  D  R  T  F  V  V  G  E  N  S  G  K  P  J  V  R  L  Q
   30625 TCAGATGATCGAACATTTGTTGTTGGTGAAAACTCAGGCAAGCCAAGTGTGCGTTTGCAA| contig00018
     381  S  D  D  R  T  F  V  V  G  E  N  S  G  K  P  S  V  R  L  Q | PirB_pVA1050

          L  E  G  H  F  I  C  G  M  L  A  D  Q  E  G  S  D  K  V  A
   30565 CTGGAAGGTCATTTTATTTGTGGCATGCTTGCGGATCAAGAAGGTTCTGACAAAGTTGCC| contig00018
     401  L  E  G  H  F  I  C  G  M  L  A  D  Q  E  G  S  D  K  V  A | PirB_pVA1050

          A  F  J  V  A  Y  E  L  F  H  P  D  E  F  G  T  E  K  O
   30505 GCGTTTAGCGTGGCTTATGAATTGTTTCATCCCGATGAATTTGGTACAGAAAAGTAG   | contig00018
     421  A  F  S  V  A  Y  E  L  F  H  P  D  E  F  G  T  E  K  -    | PirB_pVA1050



real    0m0.034s
user    0m0.020s
sys     0m0.013s
(spaln) [mrc25pgu@compute079(hali) belize]$
(spaln) [mrc25pgu@compute079(hali) belize]$ time spaln -W -KP fasta_files/W019-C029.fna

real    0m0.003s
user    0m0.000s
sys     0m0.003s
(spaln) [mrc25pgu@compute079(hali) belize]$ time spaln -Q7 -O1 -d fasta_files/W019-C029.fna refs/PirA_PirB_aa_refs.fasta
PirA_pVA1051 <     0   111 W019-C029_2   376   376  11.26   0.00  72  81  2  1  4  2
PirB_pVA1050 <     0   438 W019-C029_2   360   359  13.73   7.31 168 190  9  8 18 16

real    0m0.031s
user    0m0.013s
sys     0m0.018s
```


Output Format Options in Spaln
You can control the output using the -O flag. Here are some useful formats:
🔹 For Genomic vs Amino Acid (GvsA) alignments:
-O0   GFF3 gene format
-O1   Alignment format  
-O2   GFF3 match format  
-O3   BED format  
-O4   Exon information  
-O5   Intron information  
-O6   cDNA sequences  
-O7   Translated protein sequences  
-O10  SAM format  
-O12  Binary format  
🔹 For Amino Acid vs Amino Acid (AvsA) alignments:
-O0   Statistics
-O1   Alignment  
-O2   Sugar format  
-O3   PSL format  
-O4   XYL format  
-O5   SRAT + XYL  
-O8   CIGAR format  
-O9   Vulgar format  
-O10  SAM format
📌 To Get Tabular Output
While Spaln doesn’t directly output a simple tab-delimited table, you can use:

-O3 for BED format, which is tabular and widely used in genome browsers.
-O0 or -O2 for GFF3, which is structured and can be parsed into tables.
-O8 or -O9 for CIGAR or Vulgar, which are compact alignment formats.

Example:
spaln -Q7 -O3 -d genome.fasta proteins.faa > output.bed

🧬 To Extract Gene or CDS Sequences
Use:

-O6 to extract cDNA sequences.
-O7 to extract translated protein sequences.
-O15 to get both query and genomic segment.

Example:

spaln -Q7 -O6 -d genome.fasta proteins.faa > output.cdna

🧠 Tip: Combine with -g for Gzipped Output
If you're working with large datasets:
spaln -Q7 -O6 -g -d genome.fasta proteins.faa > output.cdna.gz


Would you like help parsing one of these formats or converting it to a spreadsheet or FASTA file?


``` bash 

mkdir fasta_files/spaln
mkdir fasta_files/spaln_aa

files=$(ls fasta_files/*.fna)

for file in $files
do
name=$(basename $file .fna)
echo $name
#time spaln -W -KP $file
#time spaln -Q7 -O1 -d $file refs/PirA_PirB_aa_refs.fasta > fasta_files/spaln/${name}.out
#time spaln -Q7 -O6 -d $file refs/PirA_PirB_aa_refs.fasta > fasta_files/spaln/${name}.aa.fasta
#time spaln -Q7 -O3 -d $file refs/PirA_PirB_aa_refs.fasta > fasta_files/spaln/${name}.bed
time spaln -Q7 -O7 -d $file refs/PirA_PirB_aa_refs.fasta > fasta_files/spaln_aa/${name}.aa.fasta
done 
```

