clostr.tab <-estimate_richness(pseq.bac, measures = "Observed")
write.csv(clostr.tab, "clostr.csv")
hist(tryout$obs ~ tryout$log)
install.packages("ggpubr")
library("ggpubr")
ggscatter(tryout, x = "obs", y = "log", 
          add = "reg.line", conf.int = TRUE, 
          cor.coef = TRUE, cor.method = "pearson",
          xlab = "Miles/(US) gallon", ylab = "Weight (1000 lbs)")
