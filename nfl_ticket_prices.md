What Drives NFL Ticket Prices?
================
Ethan Stonecipher
2026-02-11

``` r
nfl_data = read.csv("NFL_2025_Teams.csv")
```

# Understand the problem & data

All 32 NFL teams. Is average ticket price driven more by supply (stadium
seating capacity) or demand (social media followers, in millions)?

``` r
cor(nfl_data$Avg_Ticket_Price, nfl_data$Seating)
```

    ## [1] -0.1871954

``` r
cor(nfl_data$Avg_Ticket_Price, nfl_data$Social_Media_Followers)
```

    ## [1] 0.4744582

``` r
plot(Avg_Ticket_Price ~ Seating, data = nfl_data, main = 'Avg Ticket Price vs. Seating Capacity')
```

![](nfl_ticket_prices_files/figure-gfm/unnamed-chunk-3-1.png)<!-- -->

``` r
plot(Avg_Ticket_Price ~ Social_Media_Followers, data = nfl_data, main = 'Avg Ticket Price vs. Social Media Followers')
```

![](nfl_ticket_prices_files/figure-gfm/unnamed-chunk-4-1.png)<!-- -->

# Model 1: Ticket Price vs. Seating Capacity

``` r
model1 = lm(Avg_Ticket_Price ~ Seating, data = nfl_data)
model1
```

    ## 
    ## Call:
    ## lm(formula = Avg_Ticket_Price ~ Seating, data = nfl_data)
    ## 
    ## Coefficients:
    ## (Intercept)      Seating  
    ##  534.635271    -0.003164

``` r
summary(model1)
```

    ## 
    ## Call:
    ## lm(formula = Avg_Ticket_Price ~ Seating, data = nfl_data)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -158.43  -69.63  -15.35   65.59  200.15 
    ## 
    ## Coefficients:
    ##               Estimate Std. Error t value Pr(>|t|)  
    ## (Intercept) 534.635271 213.844150   2.500   0.0181 *
    ## Seating      -0.003164   0.003031  -1.044   0.3049  
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 94.22 on 30 degrees of freedom
    ## Multiple R-squared:  0.03504,    Adjusted R-squared:  0.002877 
    ## F-statistic: 1.089 on 1 and 30 DF,  p-value: 0.3049

## Diagnostic Checking

``` r
plot(model1$residuals~model1$fitted.values, main = 'Residuals vs. Fitted Values', xlab = 'Fitted Values', ylab = 'Residuals')
```

![](nfl_ticket_prices_files/figure-gfm/unnamed-chunk-7-1.png)<!-- -->

``` r
hist(model1$residuals, xlab = 'Residuals', main = 'Histogram of Residuals')
```

![](nfl_ticket_prices_files/figure-gfm/unnamed-chunk-8-1.png)<!-- -->

``` r
qqnorm(model1$residuals)
```

![](nfl_ticket_prices_files/figure-gfm/unnamed-chunk-9-1.png)<!-- -->

``` r
shapiro.test(model1$residuals)
```

    ## 
    ##  Shapiro-Wilk normality test
    ## 
    ## data:  model1$residuals
    ## W = 0.97137, p-value = 0.5381

# Model 2: Ticket Price vs. Social Media Followers

``` r
model2 = lm(Avg_Ticket_Price ~ Social_Media_Followers, data = nfl_data)
model2
```

    ## 
    ## Call:
    ## lm(formula = Avg_Ticket_Price ~ Social_Media_Followers, data = nfl_data)
    ## 
    ## Coefficients:
    ##            (Intercept)  Social_Media_Followers  
    ##                 223.86                   12.14

``` r
summary(model2)
```

    ## 
    ## Call:
    ## lm(formula = Avg_Ticket_Price ~ Social_Media_Followers, data = nfl_data)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -152.75  -56.44  -14.76   46.38  185.96 
    ## 
    ## Coefficients:
    ##                        Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)             223.857     33.414   6.700 2.01e-07 ***
    ## Social_Media_Followers   12.139      4.112   2.952  0.00608 ** 
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 84.44 on 30 degrees of freedom
    ## Multiple R-squared:  0.2251, Adjusted R-squared:  0.1993 
    ## F-statistic: 8.715 on 1 and 30 DF,  p-value: 0.006077

## Diagnostic Checking

``` r
plot(model2$residuals~model2$fitted.values, main = 'Residuals vs. Fitted Values', xlab = 'Fitted Values', ylab = 'Residuals')
```

![](nfl_ticket_prices_files/figure-gfm/unnamed-chunk-13-1.png)<!-- -->

``` r
hist(model2$residuals, xlab = 'Residuals', main = 'Histogram of Residuals')
```

![](nfl_ticket_prices_files/figure-gfm/unnamed-chunk-14-1.png)<!-- -->

``` r
qqnorm(model2$residuals)
```

![](nfl_ticket_prices_files/figure-gfm/unnamed-chunk-15-1.png)<!-- -->

``` r
shapiro.test(model2$residuals)
```

    ## 
    ##  Shapiro-Wilk normality test
    ## 
    ## data:  model2$residuals
    ## W = 0.97321, p-value = 0.5924

# Model Deployment

Seating capacity is not a significant predictor (p = 0.305), but social
media followers is (p = 0.006, R² = 0.225), so Model 2 is used to
predict the Kansas City Chiefs’ average ticket price.

``` r
chiefs = data.frame(Social_Media_Followers = c(10.30))
chiefs
```

    ##   Social_Media_Followers
    ## 1                   10.3

``` r
predict(model2, chiefs)
```

    ##       1 
    ## 348.888

The Chiefs have 10.30 million social media followers. The model
predicts an average ticket price of \$348.89, while the actual price is
\$409.43, so the model underestimates by about \$60.54.
