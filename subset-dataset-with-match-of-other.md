  a <- data.frame(a1 = sort(as.factor(a1)), b1 = c(100, 106 , 107))
  b <- data.frame(a1 = sort(as.factor(c(1 , 1 , 3))) , b2 = (105:107))
  
 subset(a , a1 %in% b$a1 & b1 %in% b$b2)

 subset(a , a1 %in% b$a1 || b1 %in% b$b2)