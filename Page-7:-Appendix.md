# Appendix

### Requirements for the correct display of imported files

The genome file needs to be in JSON Object format. The file needs to
respect some requirements:

  - start with **‘Genoverse.Genomes.’** and then the name of the genome;

  - contain the name of the chromosome such as **“1”** or **“MT”**;

  - in the chromosome element, the **size** and the **bands** are
    **required**. The size is the length of the chromosome and the bands
    can be filled with a list to display the karyotype.

Below, there is an example of the genome file for the tomato:

*Genoverse.Genomes.tomato = {*

*"1": {*

*"size": 98543444,*

*"bands": \[\]*

*},*

*"2": {*

*"size": 55340444,*

*"bands": \[\]*

*},*

*"3": {*

*"size": 70787664,*

*"bands": \[\]*

*}*

*};*



### List of Ensemble Genomes not currently available to display (As of 20.10.2019):

##### Genome files not available

Alpaca, Algerian Mouse, Armadillo, Black snup-nosed monkey, Chinese Hamster CriGri, Chinese softshell turtle, Cod, Coelacanth, Coquerel's sifaka, Damara Mole Rat, Dolphin, Flycatcher, Hyrax, Lesser hedgehog tenrec, Marmoset, Shrew, Sloth, Sooty Mangabey, Tarsier, Tilapia, Tree Shrew, Upper Galilee, Wallaby.

##### Genome file exists with wrong content

Amazon Molly, Angola Colobus, Bolivian Squirrel Monkey, Brazilian Guinea Pig, Bush baby, C. Savignyi, Capuchin, Cave Fish, Chinese Hamster CHOK1GS, Cow, Degu, Drill, Elephant, Ferret, Fugu, Golden Hamster, Golden snub nosed monkey, Guinea Pig, Hedgehog, Horse, Kangaroo rat, Lamprey, Lesser Egyptian Jebroa, Long-tailed chinchilla, Ma's night monkey, Medaka, Megabat, Microbat, Naked mole rat female, Naked mole rat male, Northern American Deer Mouse, Panda, Pig tailed macaque, Pika, Platyfish, Squirrel, Stickleback, Tasmanian Devil, Xenopus.

# References

1\. Genome Research Limited. tabix manual page. 2018.
http://www.htslib.org/doc/tabix.html. Accessed 29 Apr 2018.

2\. Genome Research Limited. samtools manual page. 2018.
http://www.htslib.org/doc/samtools.html. Accessed 29 Apr 2018.

3\. The Bioconda Team. Using Bioconda — Bioconda documentation. 2016.
https://bioconda.github.io/. Accessed 28 Apr 2018.