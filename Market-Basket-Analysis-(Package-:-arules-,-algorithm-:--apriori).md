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


#############################


# http://rstudio-pubs-static.s3.amazonaws.com/17474_4cd0495471b54f29b063cb8cbe2bc2e0.html



# examine the frequency of items
itemFrequency(groceries[, 1:3])

# plot the frequency of items
itemFrequencyPlot(groceries, support = 0.1)

itemFrequencyPlot(groceries, topN = 20)



# a visualization of the sparse matrix for the first five transactions
image(groceries[1:5])

# visualization of a random sample of 100 transactions
image(sample(groceries, 100))

## Step 3: Training a model on the data ----
library(arules)

# default settings result in zero rules learned
apriori(groceries)

# set better support and confidence levels to learn more rules
groceryrules <- apriori(groceries, parameter = list(support = 0.006, confidence = 0.25, 
                                                    minlen = 2))

groceryrules

## Step 4: Evaluating model performance ---- summary of grocery association
## rules
summary(groceryrules)


# look at the first three rules
inspect(groceryrules[1:3])

## Step 5: Improving model performance ----

# sorting grocery rules by lift
inspect(sort(groceryrules, by = "lift")[1:5])

# finding subsets of rules containing any berry items
berryrules <- subset(groceryrules, items %in% "berries")
inspect(berryrules)

# finding subsets of rules that precede soda purchases
sodarules <- subset(groceryrules, rhs %pin% "soda")
inspect(sodarules)

top.soda.rules <- head(sort(sodarules, by = "lift"), 5)
inspect(top.soda.rules)


# writing the rules to a CSV file
write(groceryrules, file = "groceryrules.csv", sep = ",", quote = TRUE, row.names = FALSE)

# converting the rule set to a data frame
groceryrules_df <- as(groceryrules, "data.frame")
str(groceryrules_df)



write.csv(Groceries , "Groceries.csv" )



