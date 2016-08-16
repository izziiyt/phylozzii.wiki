#Overview
Branco is bioinformatics software for assessing evolutionary conservation of orthologus multiple alignments. Inputs are a phylogenetic tree (Newick Format), a probablistic evolution model and multiple alignments (Mutation Annotation Format) and outputs is Expected Branch Length Score (EBLS). EBLS is statistical expectaion of how long the nucleotide conserved without mutations in phylogenetic tree.

#Smaple
* branco-0.2.1

```bash
$ java -jar branco-0.2.1.jar --help
branco 0.2.1
Usage: branco [options]

  -t, --target <string>    target species
  -o, --out <file>         a directory to put output files, default is current working directory
  -h, --help               prints this usage text
  -v, --version            prints version
 
$ java -jar branco-0.2.1.jar -o output.wig -t hg19 -nw resources/branco/sample.nh -p resources/branco/sample.param resources/branco/chr21.sample.maf

```
