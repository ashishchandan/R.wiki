## "https://flowingdata.com/2010/01/21/how-to-make-a-heatmap-a-quick-and-easy-solution/"

## nba <- read.csv("http://datasets.flowingdata.com/ppg2008.csv", sep=",")


nba <- read.csv("ppg2008.csv", sep=",")
nba <- nba[order(nba$PTS), ]
head(nba)

row.names(nba) <- nba$Name

ncol(nba)
nba <- nba[ , 2:ncol(nba)]

nba_matrix <- data.matrix(nba)



nba_heatmap <- heatmap(nba_matrix, Rowv=NA, Colv=NA, 
                       col = terrain.colors(256), scale="column", margins=c(5,10))

?heatmap
?cm.colors

##############################################################
