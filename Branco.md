#Overview
Branco is bioinformatics software for assessing evolutionary conservation of orthologus multiple alignments. Inputs are a phylogenetic tree (Newick Format), a probablistic evolution model and multiple alignments (Mutation Annotation Format) and outputs is Expected Branch Length Score (EBLS). EBLS is statistical expectaion of how long the nucleotide conserved without mutations in phylogenetic tree.

#Build

see READEME.md

#Smaple
* branco-0.2.1  

####printing help message

```bash
$ java -jar branco/target/scala-2.11/branco-0.2.1.jar --help
branco 0.2.1
Usage: branco [options] <File> <File> <File | Directory>

  -o, --out <Prefix-Path>  output prefix path (prefix), it means path will be such as <Prefix-Path>.bls.wig
  -r, --reg                expected branch length scores will be scalled 0 to 1
  -t, --target <String>    target species' name
  -z, --gzip              output will be gzip compressed
  -h, --help               prints this usage text
  -v, --version            prints version
  <File>                   parameters of probablistic evolution model
  <File>                   .nh file
  <File>                   .maf file
```

#####applying to sample data

```bash
$ java -jar branco-0.2.1.jar -r -o target/sample -t hg19 branco/src/test/resources/test3.param branco/src/test/resources/test3.nh branco/src/test/resources/test3.maf
Output path for ebls is : target/sample.bls.wig
Output path for eblsa is : target/sample.blsa.wig
---and other messages---
$cat target/sample.bls.wig
## Branch Length Score in the tree. Target species is hg19.
variableStep    chrom=chr21
16091775        0.15834082828585555
16091776        0.16151907384647154
16091777        0.7766450878948734
16091778        0.1609479244910848
16091779        0.7766450878948734
16091780        0.16338259861226553
16091783        0.8997181979741983
16091785        0.899837208691056
16091786        0.6954746843185469
16091787        0.8997862322149931

variableStep    chrom=chr21
16091789        0.8997912218277508
16091790        0.8997912218277508
---and other messages---
```
