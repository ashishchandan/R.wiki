## Import "AUTHORIZATION_ATTR_MASTER_FINAL_FLAT"

input <- RxTextData("Analytics_POC/market_basket/AUTHORIZATION_ATTR_MASTER_FINAL_FLAT", delimiter = "~")  

rxImport(input, outFile = "AUTHORIZATION_ATTR_MASTER_FINAL_FLAT.xdf", 
         overwrite = TRUE , 
         colInfo = list(V1 = list(type= "character", newName ="Attr_name"),
                        V2 = list(type= "character", newName ="Acc_no"),
                        V3= list(newName = "Update_date")), 
         transforms = list(Update_date = as.Date(Update_date , format = "%Y-%m-%d"), 
                           Acc_no = as.double(Acc_no) ) , varsToDrop = c("V4", "V5")
)


rxGetInfo("AUTHORIZATION_ATTR_MASTER_FINAL_FLAT.xdf" , getVarInfo = TRUE , n = 5)

## Create "AUTHORIZATION_ATTR" dataframe from "AUTHORIZATION_ATTR_MASTER_FINAL_FLAT.xdf" 
## for applying apriori algorithm 
AUTHORIZATION_ATTR <- rxDataStep(inData = "AUTHORIZATION_ATTR_MASTER_FINAL_FLAT.xdf" , varsToKeep = c("Attr_name" , "Acc_no"))

## sort the dataframe by Acc_no
AUTHORIZATION_ATTR <- AUTHORIZATION_ATTR[order(AUTHORIZATION_ATTR$Acc_no),]

## convert Acc_no into factor and sumrise it to get count of each account no.
## create a dataframe to store unique_Acc_no and its count
## please note that first Acc_co is converted into factor and 
## then it has been sumrised to get counts.
## instead of using F(Acc_no) in rxSummary itself as later is taking longer time.
AUTHORIZATION_ATTR$Acc_no_F <- as.factor(AUTHORIZATION_ATTR$Acc_no)
Uniqie_Acc_no <- as.data.frame(
  rxSummary(~Acc_no_F , data = AUTHORIZATION_ATTR)$categorical)

## filturing the count for greater than one.

Uniqie_Acc_no <- Uniqie_Acc_no[Uniqie_Acc_no$Counts >1 , ]

colnames(Uniqie_Acc_no) <- c("Acc_no" , "Counts")

## merge to get only accounts whose count is more than one 

AUTHORIZATION_ATTR <- merge(x = AUTHORIZATION_ATTR, y = Uniqie_Acc_no, by = "Acc_no", all.x = TRUE)

AUTHORIZATION_ATTR1 <- AUTHORIZATION_ATTR[complete.cases(AUTHORIZATION_ATTR$Counts), ]
## complete.cases is used to remove all Counts = NA rows.


#_____________

## Keeping only Acc_no and Attr_name in the dataset
AUTHORIZATION_ATTR1 <- AUTHORIZATION_ATTR1[ , 1:2]
head(AUTHORIZATION_ATTR1)

## convert Acc_no and Attr_name into factor 
## to convert the dataframe into transactions
AUTHORIZATION_ATTR1$Acc_no <- as.factor(AUTHORIZATION_ATTR1$Acc_no)
AUTHORIZATION_ATTR1$Attr_name <- as.factor(AUTHORIZATION_ATTR1$Attr_name)

AUTHORIZATION_ATTR1 <- AUTHORIZATION_ATTR1[c(2 , 1)]

head(AUTHORIZATION_ATTR1)

# row number in AUTHORIZATION_ATTR1 are not in order. 
# create another dataframe
a_df1 <- data.frame(
  Acc_no = as.factor(AUTHORIZATION_ATTR1$Acc_no), 
  Attr_name = as.character(AUTHORIZATION_ATTR1$Attr_name)) 

# convert a dataframe with uniqie combination of Acc_no & Attr_name
a_df2 <- unique(a_df1)

head(a_df2)

# aggregate Attr_name on the basis of Acc_no to form transactions/bucket 
# for each account
agga <- aggregate(a_df2$Attr_name~a_df2$Acc_no, a_df2, paste, sep = ",")
class(agga)
head(agga)
colnames(agga) <- c("Acc_no" , "Attr_names")

# collapse all Attr seperated by "," for each account
l <- lapply(agga$Attr_names , paste , collapse=",")

l <- as.character(l)

head(l)


# convert all the attri in one char each line seperated by "\n"
l1 <- paste(l , collapse = "\n")
cat(l1)
l1

# write the string into a external file.
write(l1 , file = "tran")

# read the file into a variable
a <- read.transactions("tran" , format = "basket", sep=",")

inspect(a[1:5])

head(a)

# Use apriori to get rules.
a1 <- apriori(a , parameter = list(supp = 0.001, conf = 0.1))

inspect(a1)
summary(a1)

inspect(sort(a1 , by = "lift")[1:15])



##############################################
##############################################
AUTHORIZATION_ATTR12_tran <- as(AUTHORIZATION_ATTR12,  "transactions")

inspect(AUTHORIZATION_ATTR12_tran[1:5])
rules12 <- apriori(AUTHORIZATION_ATTR12_tran , parameter = list(supp = 0.001, conf = 0.1))
summary(rules12)
inspect(rules12)
head(AUTHORIZATION_ATTR12_tran)
class(rules1)

head(AUTHORIZATION_ATTR1)
##########################################################################
head(as.character(AUTHORIZATION_ATTR1$Acc_no))
AUTHORIZATION_ATTR1$Acc_no <- as.character(AUTHORIZATION_ATTR1$Acc_no)

###############################################

cat(AUTHORIZATION_ATTR1)
write.csv(AUTHORIZATION_ATTR1 , file = "AUTHORIZATION_ATTR1.csv")

a <- read.csv("AUTHORIZATION_ATTR1.csv")

head(a)

AUTHORIZATION_ATTR2 <- read.transactions("AUTHORIZATION_ATTR1.csv", format = c("single"), sep = ",")

inspect(AUTHORIZATION_ATTR1_tran)
rules <- apriori(AUTHORIZATION_ATTR1_tran , parameter = list(supp = 0.001, conf = 0.1))
summary(rules)
inspect(rules)
