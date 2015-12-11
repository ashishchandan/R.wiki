a1 <- data.frame(a = c(1,1,1,2,2,3,3,3,3,3) , b = 1:10)


b1 <- ave(a1$b , a1$a , FUN = function(x) c(NA , x[1:(length(x)-1)]))

cbind(a1 ,b1 )

_______________________________________________________________________________________________________

SQL query


select a ,b,lag(b,1,NULL) over (partition by a order by --) as b1 from a1
order by a,b;

-----------------------------------------------------------------------------
http://topbullets.com/2015/03/15/rank-over-partition-by-in-r-easiest-method-to-follow/