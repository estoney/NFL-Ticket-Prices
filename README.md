# NFL Ticket Prices

**Is an NFL team's average ticket price driven more by supply (stadium size) or demand (fan following)?**

A simple linear regression analysis in R comparing two possible drivers of average home ticket price across all 32 NFL teams: stadium seating capacity and social media followers.

**[Read the full analysis with charts →](nfl_ticket_prices.md)**

## Data

One row per NFL team (32 teams) with team, stadium, location, seating capacity, average ticket price, and social media followers (in millions). File: `NFL_2025_Teams.csv`.

## Approach

1. **Exploration:** ticket price has a weak negative correlation with seating capacity (−0.19) and a moderate positive correlation with social media followers (0.47).
2. **Model 1:** ticket price on seating capacity.
3. **Model 2:** ticket price on social media followers.
4. **Diagnostics:** for both models, the residuals are centered on zero with roughly constant spread, and the Shapiro-Wilk test finds no evidence against normality (p = 0.54 and 0.59).

## Results

| | Model 1: Seating capacity | Model 2: Social media followers |
|---|---|---|
| Slope | −\$0.003 per seat | +\$12.14 per million followers |
| p-value | 0.305 | 0.006 |
| R² | 0.035 | 0.225 |
| Significant? | No | Yes |

Demand matters more than supply: fan following is a significant predictor of ticket price, while stadium size is not. Social media followers explain about 22.5% of the variation in ticket prices.

**Example:** with 10.30 million followers, the Kansas City Chiefs' predicted average ticket price is **\$348.89**. Their actual price is \$409.43, so the model underestimates by about \$60.54.

## How to run it

1. Install [R](https://www.r-project.org/) and [RStudio](https://posit.co/download/rstudio-desktop/). The analysis uses base R only.
2. Open `nfl_ticket_prices.Rmd` in RStudio with `NFL_2025_Teams.csv` in the same folder.
3. Click **Knit** to run every step and rebuild `nfl_ticket_prices.md` with all charts.

## Files

| File | What it is |
|---|---|
| `nfl_ticket_prices.md` | The knitted report with every chart and output (view this on GitHub) |
| `nfl_ticket_prices.Rmd` | The R Markdown source |
| `nfl_ticket_prices_files/` | Chart images used by the report |
| `NFL_2025_Teams.csv` | Team-level data |

## Limitations

- Only 32 teams, so estimates are imprecise
- Each model uses a single predictor; team success, market size, and opponent also affect prices
- Social media followers is a rough stand-in for demand

## Author

Ethan Stonecipher, University of Kansas (BSAN 415)

## License

The code is released under the MIT License (see LICENSE).
