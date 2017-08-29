I was inspired to create this project by a [Wired article](https://www.wired.com/2014/01/how-to-hack-okcupid/) published in 2014. The protagonist, Chris McKinlay (a math PhD candidate), was having poor results with online dating in LA. He wasn't getting many responses to his profile or messages. He undertook the following:

1) Scraped thousands of female OkCupid profiles in the LA area.
2) Clustered them using a K-Modes algorithm.
3) Selected two clusters as being of interest.
4) Created a custom profile for each cluster.
5) Used a bot to have his custom profiles visit every profile in its cluster. 

He then went on 55 dates that summer. 

My goal was to replicate his clustering and the creation of custom profiles. Rather than scraping OkCupid, I found a data set of 70k OkCupid profiles scraped by Emil Kierkegaard in 2016. It was controversial for Emil to scrape and publish the data, but, admittedly, a convenience for me. I then did the following:

1) Subsetted the data to 25k females that are interested in men.
2) OkCupid lets users pick which of >2k questions to answer. This resulted in a sparse table. I further subsetted the table to just the 250 most commonly answered questions.
3) Dummified the categorical variables resulting in >4k features.
4) Tried multiple clustering algorithms:

   a) Hierarchical Clustering resulted in only three clusters and a highly cluttered dendrogram.

   b) Hierarchical DBScan caused a failures in the plot and poor results.

   c) K-Modes was very slow and resulted in a bad silhouette score. I have the impression that the code that I found online isn't nearly as well-developed and supported as many of the other libraries available. It's unfortunate because K-Modes is supposed to handle categorical variables well.

   d) K-Means returned a decent result and produced an elbow at clusters=5. 

5) Based on the K-Means result, I computed the mode for each feature in each of the five clusters and created a model profile that should produce a high match percentage in OkCupid. 

For further work, it might be worthwhile to adjust the parameters (perhaps doing some sort of grid search) on the K-Modes algorithm and see if it returns better results. On my own computer, it took several hours to do one run through of K-Modes. On EC2 with an m3.xlarge instance, it still took about an hour. A grid search could take days. In the Wired article, McKinlay did use lots of computing resources and time to do his project. 








