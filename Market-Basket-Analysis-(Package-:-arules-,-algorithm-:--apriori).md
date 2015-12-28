getwd()
setwd("/home/achand006c/RevoR")

install.packages('arules', type='source')
install.packages("arules")
y
y
packageurl <- "https://cran.r-project.org/src/contrib/Archive/arules/arules_0.1-0.tar.gz"
install.packages(packageurl, contriburl=NULL, type="source")

library(arules)

data(package = "arules")  # to list dataset with the packege

data(Groceries)  # upload the dataset
class(Groceries)
summary(Groceries)
str(Groceries)


inspect(Groceries[1:3])  # to check item in first three transitions

inspect(Groceries[500:505])

itemFrequency(Groceries[ , 1]) # to check frequency/support of first item.

itemFrequency(Groceries[ , 1:4])


# to plot support/item plot with minimum support of 0.001 or 1%.
# or plot for the items which are present 1 or more % of total transactions.
itemFrequencyPlot(Groceries,support = 0.001)

#to plot frequency/item having top 20 support or frequency,

itemFrequencyPlot(Groceries,topN=20,type="absolute")

#to plot support/item having top 20 support or frequency,
itemFrequencyPlot(Groceries,topN=20)



#####################################################################################

# Build apriori model

rules <- apriori(Groceries) # will use default support and cond. values 
                            # i.e.parameter = list(supp = 0.1, conf = 0.8)


rules <- apriori(Groceries , parameter = list(supp = 0.001, conf = 0.8))


rules <- apriori(Groceries , parameter = list(supp = 0.001, conf = 0.8 , minlen = 2))
#  minlen = 2 => there should be minimum of two items in a transition. 

rules
summary(rules)

# to see rules

inspect(rules) # will list all rules
inspect(rules[1:5])

inspect(sort(rules , by = "support "))

inspect(sort(rules , by = "support"))
inspect(sort(rules , by = "confidence"))
inspect(sort(rules , by = "lift")[1:4])




write.csv(Groceries , "Groceries.csv" )


