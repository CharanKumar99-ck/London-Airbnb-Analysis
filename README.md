# London Airbnb Analysis

Data visualisation project that uses London Airbnb listings to guide a property management company's expansion from 40 to 80 properties.

*Coursework project (M512 Data Visualisation and Communication, MSc Data Science, AI & Digital Business, Gisma University of Applied Sciences).*

## Problem
The client is a London property management company with 40 Airbnb listings across 6 boroughs, planning to grow to 80 properties within 12 months. The question: which locations, property types and booking policies are associated with higher revenue?

## Data
- Source: [Inside Airbnb, London listings](https://insideairbnb.com/get-the-data/)
- 92,638 listings and 90 columns; no duplicate rows or listing IDs
- Kept 12 columns needed for the analysis (price, borough, property type, Superhost status, reviews, availability, estimated revenue and occupancy, minimum nights, capacity, host portfolio size)
- Removed incomplete rows and the top 1% most expensive listings: **48,122 listings** in the final dataset
- The data file is not included in this repository.

## Seven insights
| # | Question | Finding |
|---|---|---|
| 1 | Do the highest-priced boroughs earn the most? | Not always. Westminster leads on both price and revenue, but Kensington and Chelsea charges more per night than the City of London while earning less per year |
| 2 | Do Superhosts earn more? | Yes: about £28,300 vs £13,300 average annual revenue, with roughly twice the occupancy |
| 3 | Does the minimum stay matter? | 1–2 night minimums earn the most (about £20,000); 31+ nights earn about £5,400 |
| 4 | Does more availability mean more revenue? | Revenue peaks at 274–319 available days (about £25,100), but year-round listings earn less (about £13,900) |
| 5 | Do larger hosts earn more per listing? | Hosts with 6+ listings average about £22,500 per listing vs £13,300 for single-listing hosts |
| 6 | Do bigger properties earn more? | Yes: from about £4,900 for 1 guest to about £40,100 for 10 guests |
| 7 | Which property types are booked most? | Private rooms in guest suites and lofts have the highest occupancy, but with few listings |

Each insight includes the business reason, the chart choice and an interpretation for the client.

## Recommendations
- Judge locations by estimated revenue, not price alone
- Consider shorter minimum stays, allowing for cleaning costs
- Review availability per property; year-round availability is not best
- Favour higher-capacity properties, alongside cost and demand
- Research high-occupancy, low-supply property types as possible opportunities

## Tools
Python, pandas, matplotlib, seaborn

## How to run
1. Download the London `listings.csv` from the Inside Airbnb link above (the detailed listings file).
2. Change the file path in the data-loading cell to where you saved it.
3. Install the libraries: `pip install pandas numpy matplotlib seaborn jupyter`
4. Run all cells.

## Limitations
- The data is observational, so the results show associations, not causes. For example, Superhosts may earn more because of other factors.
- Revenue and occupancy are Inside Airbnb estimates, not actual bookings.
- Removing incomplete rows dropped about 44,000 listings, which may bias the results.
- Costs, property prices and demand trends were not included, so the analysis cannot say what is most *profitable*.
- Inside Airbnb data is updated regularly, so a new download will give slightly different numbers.
