#Running a few assemblies to get a feel about how they work
 - metaSPAdes +
 - MEGAHIT +
 - SKESA - 
  - some weird memory error, communication with dev

#metaSPAdes
#Mapping reads to scaffolds to get coverage+GC stats
 - script in /scripts
 - screwed up outm arg, two days of mapping lost :p 

#convert sam to bam with SORTING
`samtools view -bShu filename.sam | samtools sort -m 97G -@3 - -o outfile.bam
samtools index outfile.bam`

#binned with metabat super quick and I don't like it ; p
###NEED TO LOOK MORE!

#taxonomy with Kraken
#installed quick and successful!


#tried to use CAT / BAT but disk limit did not allow to download the database...

