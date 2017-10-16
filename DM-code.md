### Case study 1 R code
```
library(ggplot2)
library(plyr)
library(dplyr)

## Read demograph data
houseData <- read.csv("dunnhumby_The-Complete-Journey/dunnhumby - The Complete Journey CSV/hh_demographic.csv", header = T)
head(houseData)

## Read transaction data
travel_data = read.csv("./dunnhumby_The-Complete-Journey/dunnhumby - The Complete Journey CSV/transaction_data.csv", header = T)
transaction = travel_data[, c("household_key","BASKET_ID", "QUANTITY","SALES_VALUE")]
summary(transaction)
House_sum <- aggregate(cbind(QUANTITY,SALES_VALUE) ~  household_key,
                       data = transaction, sum)
Total <- merge(House_sum, houseData, by = "household_key", all = T)
Total_noNA <- na.omit(Total) # remove the missing values

## Calcualte the spend per year for each household
Total_noNA$Ave_Spend <- Total_noNA$SALES_VALUE/2

## Read coupon info
coupon <- read.csv("dunnhumby_The-Complete-Journey/dunnhumby - The Complete Journey CSV/coupon_redempt.csv")
campaign <- read.csv("dunnhumby_The-Complete-Journey/dunnhumby - The Complete Journey CSV/campaign_table.csv")
campaign <- merge(Total_noNA, campaign, by = "household_key", all = F)

## Product info
products <- read.csv("dunnhumby_The-Complete-Journey/dunnhumby - The Complete Journey CSV/product.csv", header = T)

## Distribution of variables
# Age vs matital status
ggplot(houseData, aes(x=AGE_DESC, fill=MARITAL_STATUS_CODE)) + 
  geom_histogram(stat = "count") +
  labs(x="Age") +
  scale_fill_discrete(name="Marital status",
                    breaks=c("B","A","U"),
                    labels=c("Single","Married","Unknown"))
# Age vs household size
ggplot(houseData, aes(x=AGE_DESC, fill=HOUSEHOLD_SIZE_DESC)) + 
  geom_histogram(stat = "count") +
  labs(x="Age", fill="Household size",title="Household age distribution")

# Age vs kid
ggplot(houseData, aes(x=AGE_DESC, fill=KID_CATEGORY_DESC)) + 
  geom_histogram(stat = "count") +
  labs(x="Age", fill="No. of kids")

# Age vs homeowner
ggplot(houseData, aes(x=AGE_DESC, fill=HOMEOWNER_DESC)) + 
  geom_histogram(stat = "count") +
  labs(x="Age", fill="Home ownership")

# Income vs Age
levels(houseData$INCOME_DESC)
houseData$INCOME_DESC <- factor(houseData$INCOME_DESC, levels = c("Under 15K", "15-24K","25-34K","35-49K","50-74K","75-99K",
                                                                  "100-124K","125-149K","150-174K","175-199K","200-249K","250K+"))
ggplot(houseData, aes(x=INCOME_DESC, fill=AGE_DESC)) + 
  geom_histogram(stat = "count") +
  labs(x="Income", fill="Age")
  
# Income vs Household size
ggplot(houseData, aes(x=INCOME_DESC, fill=HOUSEHOLD_SIZE_DESC)) + 
  geom_histogram(stat = "count") +
  labs(x="Income", fill="Household size", title= "Income distribution")

# Household size vs marital status
ggplot(houseData, aes(x=HOUSEHOLD_SIZE_DESC, fill=MARITAL_STATUS_CODE)) + 
  geom_histogram(stat = "count")+
  labs(x="Household size") +
  scale_fill_discrete(name="Marital status",
                    breaks=c("B","A","U"),
                    labels=c("Single","Married","Unknown"))

# Household size vs kids
ggplot(houseData, aes(x=HOUSEHOLD_SIZE_DESC, fill=HH_COMP_DESC)) + 
  geom_histogram(stat = "count")+
  labs(x="Household size", fill="Home component")

# Income vs marital status
ggplot(houseData, aes(x=INCOME_DESC, fill=MARITAL_STATUS_CODE)) + 
  geom_histogram(stat = "count")+
  labs(x="Household size") +
  scale_fill_discrete(name="Marital status",
                      breaks=c("B","A","U"),
                      labels=c("Single","Married","Unknown"))

# Income vs homeowner
ggplot(houseData, aes(x=INCOME_DESC, fill=HOMEOWNER_DESC)) + 
  geom_histogram(stat = "count") +
  labs(x="Income", fill="Home ownership")

ggplot(hh, aes(x=INCOME_DESC, fill=HOMEOWNER_DESC)) + 
  geom_histogram(stat = "count") +
  labs(x="Income", fill="Home ownership")

# Yearly spend
ggplot(Total_noNA, aes(x=Ave_Spend)) +
  geom_density(alpha=.2, fill= "#FF6666") +
  labs(x = "Yearly spend", title="Yearly spending distribution
")

# Income vs spending
ggplot(Total_noNA, aes(INCOME_DESC, Ave_Spend)) +
  geom_point(alpha=0.2, color="orange")

Income_spend1 <- Total_noNA %>%
  group_by(INCOME_DESC) %>%
  summarise(meanSpend = mean(Ave_Spend),
            sdSpend = sd(Ave_Spend),
            nSpend = n(),
            SESpend = sd(Ave_Spend)/sqrt(n()))

ggplot(Income_spend1, aes(x=INCOME_DESC, y=meanSpend)) + 
  geom_bar(position=position_dodge(), stat="identity") +
  geom_errorbar(aes(ymin=meanSpend-SESpend, ymax=meanSpend+SESpend),
                width=.2,                    # Width of the error bars
                position=position_dodge(.9)) +
  labs(x="Income", y ="Yearly Spending")

## Age vs Spend
Age_spend <- Total_noNA %>%
  group_by(AGE_DESC) %>%
  summarise(meanSpend = mean(Ave_Spend),
            sdSpend = sd(Ave_Spend),
            nSpend = n(),
            SESpend = sd(Ave_Spend)/sqrt(n()))

ggplot(Age_spend, aes(x=AGE_DESC, y=meanSpend)) + 
  geom_bar(position=position_dodge(), stat="identity") +
  geom_errorbar(aes(ymin=meanSpend-SESpend, ymax=meanSpend+SESpend),
                width=.2,                    # Width of the error bars
                position=position_dodge(.9)) +
  labs(x="Age", y ="Yearly Spending")

# Household size vs spending
Size_spend <- Total_noNA %>%
  group_by(HOUSEHOLD_SIZE_DESC) %>%
  summarise(meanSpend = mean(Ave_Spend),
            sdSpend = sd(Ave_Spend),
            nSpend = n(),
            SESpend = sd(Ave_Spend)/sqrt(n()))

ggplot(Size_spend, aes(x=HOUSEHOLD_SIZE_DESC, y=meanSpend)) + 
  geom_bar(position=position_dodge(), stat="identity") +
  geom_errorbar(aes(ymin=meanSpend-SESpend, ymax=meanSpend+SESpend),
                width=.2,                    # Width of the error bars
                position=position_dodge(.9)) +
  labs(x="Household size", y ="Yearly Spending")

# kid size vs spending
Kids_spend <- Total_noNA %>%
  group_by(KID_CATEGORY_DESC) %>%
  summarise(meanSpend = mean(Ave_Spend),
            sdSpend = sd(Ave_Spend),
            nSpend = n(),
            SESpend = sd(Ave_Spend)/sqrt(n()))

ggplot(Kids_spend, aes(x=KID_CATEGORY_DESC, y=meanSpend)) + 
  geom_bar(position=position_dodge(), stat="identity") +
  geom_errorbar(aes(ymin=meanSpend-SESpend, ymax=meanSpend+SESpend),
                width=.2,                    # Width of the error bars
                position=position_dodge(.9)) +
  labs(x="Kids number", y ="Yearly Spending")

# Homeowner vs spending
Owner_spend <- Total_noNA %>%
  group_by(HOMEOWNER_DESC) %>%
  summarise(meanSpend = mean(Ave_Spend),
            sdSpend = sd(Ave_Spend),
            nSpend = n(),
            SESpend = sd(Ave_Spend)/sqrt(n()))

ggplot(Owner_spend, aes(x=HOMEOWNER_DESC, y=meanSpend)) + 
  geom_bar(position=position_dodge(), stat="identity") +
  geom_errorbar(aes(ymin=meanSpend-SESpend, ymax=meanSpend+SESpend),
                width=.2,                    # Width of the error bars
                position=position_dodge(.9)) +
  labs(x="Home ownership", y ="Yearly Spending")

## coupon redem
coupon_redem <- as.data.frame(table(coupon$household_key))
names(coupon_redem)[1] <- "household_key"
coupon_redem_noNA <- na.omit(merge(coupon_redem, Total_noNA, by="household_key"))

## Age vs coupon
Age_coupon <- coupon_redem_noNA %>%
  group_by(AGE_DESC) %>%
  summarise(meanCoupon = mean(Freq),
            sdCoupon = sd(Freq),
            nCoupon = n(),
            seCoupon = sd(Freq)/sqrt(n()))
ggplot(Age_coupon, aes(x=AGE_DESC, y=meanCoupon)) + 
  geom_bar(position=position_dodge(), stat="identity") +
  geom_errorbar(aes(ymin=meanCoupon-seCoupon, ymax=meanCoupon+seCoupon),
                width=.2,                    # Width of the error bars
                position=position_dodge(.9)) +
  labs(x="Age", y ="No. of Coupon")

## Income vs coupon
Income_coupon <- coupon_redem_noNA %>%
  group_by(INCOME_DESC) %>%
  summarise(meanCoupon = mean(Freq),
            sdCoupon = sd(Freq),
            nCoupon = n(),
            seCoupon = sd(Freq)/sqrt(n()))
ggplot(Income_coupon, aes(x=INCOME_DESC, y=meanCoupon)) + 
  geom_bar(position=position_dodge(), stat="identity") +
  geom_errorbar(aes(ymin=meanCoupon-seCoupon, ymax=meanCoupon+seCoupon),
                width=.2,                    # Width of the error bars
                position=position_dodge(.9)) +
  
  labs(x="Income", y ="No. of Coupon")

## Spending vs coupon
names(coupon_redem_noNA)
ggplot(coupon_redem_noNA, aes(x=Freq, y=SALES_VALUE, color=KID_CATEGORY_DESC)) + 
  geom_jitter() +
  geom_smooth(se = FALSE, method = "loess")+
  scale_color_manual(values=c("#FF3333" ,"#0033FF","#99CCFF","#FF9999"))+
  labs(x="No. of Coupon", y = "Yearly spending", color="No. of kids")

## Product category
products_tbl <- as.data.frame(table(products$DEPARTMENT))
products_tbl <- products_tbl[order(products_tbl$Freq, decreasing = T),]
topDept <- head(products_tbl,10)

ggplot(topDept, aes(x=Var1, y=Freq)) + 
  geom_bar(stat = "identity")+
  labs(x="Department", y = "Counts") 
```

