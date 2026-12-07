# A Quantitative Guide to First-Time Homebuying in Singapore

Our goal was to help young adults make informed decisions about their first home in Singapore. The presentation starts with a problem familiar to first-time buyers. Much of the advice they hear comes from personal experience or social media, while mortgage rates, resale prices and housing policies change. We turned that advice into questions we could test and used a realistic purchase scenario to show the trade-offs. [Project presentation, slides 2–6 and 31](CC0002%20Project%20Group%203.pdf#page=2)

| Part | Question | Where to find it |
| --- | --- | --- |
| 1. Filtering through the hype | Does HDB resale appreciation always exceed the interest paid when a buyer takes a large loan? | [Notebook](test.ipynb) · [Slides 5–15](CC0002%20Project%20Group%203.pdf#page=5) |
| 2. Scenario-based decision-making | How much would a Punggol BTO or private condo cost a newlywed graduate couple buying in 2023, upfront and each month? | [Notebook](test.ipynb) · [Slides 16–23](CC0002%20Project%20Group%203.pdf#page=16) |
| 3. HDB vs condo over 50 years | How might events such as reaching the minimum occupation period, lease decay and possible collective sale affect the two properties over time? | [Slides 24–29](CC0002%20Project%20Group%203.pdf#page=24) |

Part 3 is an illustrative timeline from the presentation. Its value ranges describe scenarios, and the notebook implements the historical and affordability analyses in Parts 1 and 2. Executive condominiums appear in the deck's broader scope, while the worked purchase comparison uses a BTO and private condo-sized units.

## How we found and selected the data

We started with the fields needed to answer each question. To test the borrowing claim we needed historical selling prices and borrowing rates for the same months. To build the Punggol scenario we needed 2023 local prices for both housing options, a household income estimate, and inputs for financing and upfront costs. The notebook's source links and the presentation references record the publishers. The steps below describe how to locate the same series today. The original search queries and the precise URA export filters are undocumented.

### 1. HDB resale prices for historical appreciation

We used the Housing & Development Board's **Resale Flat Prices** collection on data.gov.sg because it provides completed resale transactions with the transaction month, selling price, town, floor area, storey range and lease commencement year. Those fields let us compare a defined segment over time. Look up the collection under HDB and select the four periods beginning in January 2000. The collection also lists an earlier file. [HDB Resale Flat Prices collection](https://data.gov.sg/collections/189/view)

| CSV in `data/ResaleFlatPrices/` | Coverage in the repository | Rows |
| --- | --- | ---: |
| Resale Flat Prices (Based on Approval Date), 2000 - Feb 2012.csv | Jan 2000–Feb 2012 | 369,651 |
| Resale Flat Prices (Based on Registration Date), From Mar 2012 to Dec 2014.csv | Mar 2012–Dec 2014 | 52,203 |
| Resale Flat Prices (Based on Registration Date), From Jan 2015 to Dec 2016.csv | Jan 2015–Dec 2016 | 37,153 |
| Resale flat prices based on registration date from Jan-2017 onwards.csv | Jan 2017–Oct 2025 | 217,894 |

The notebook concatenates the four files into 676,901 rows. The first file uses approval dates and later files use registration dates. To construct a comparable lease-age measure across all four files, we estimate remaining lease from the transaction year, lease commencement year and a 99-year starting lease. The earliest two files lack a `remaining_lease` column.

### 2. MAS domestic interest rates for mortgage simulations

We used the Monetary Authority of Singapore's **Domestic Interest Rates** service for the Singapore Overnight Rate Average (SORA). Search the service for the daily SORA series. The saved export, [`data/sora.csv`](data/sora.csv), contains multiple tables, so the notebook reads the SORA block at its saved row offsets, removes repeated header and separator rows, and fills in the year and month on rows where the export omits them. [MAS Domestic Interest Rates](https://eservices.mas.gov.sg/Statistics/dir/DomesticInterestRates.aspx)

The parsed daily series runs from 1 July 2005 to 21 October 2025. For the simulations we use monthly means of daily SORA from August 2005 through October 2025, and add a modeled bank spread of 0.5 percentage points. A monthly average and spread make it possible to replay rate changes using the same time steps as the property data. The October average uses the available days through 21 October.

### 3. Graduate Employment Survey for the income proxy

The slides identify a gap in the evidence. They cite no direct income series for newlywed first-time buyers with two incomes and no children. We used the Ministry of Education's **Graduate Employment Survey** on data.gov.sg as a proxy for two recent graduates. Locate the survey covering NTU, NUS, SIT, SMU, SUSS and SUTD and use the gross monthly mean field. The local copy, [`data/ges.csv`](data/ges.csv), covers survey years 2013–2023. [MOE Graduate Employment Survey](https://data.gov.sg/datasets/d_3c55210de27fcccda2ed0c63fdd2b352/view)

For 2023, the notebook averages the 132 degree-programme rows with a numeric `gross_monthly_mean` and doubles the result to get **S$9,101.77 per month**. Each usable row contributes equally. This gives us a consistent income assumption for both homes, with uncertainty from programme mix and the gap between starting salaries and earnings at the time of purchase. [Slide 19](CC0002%20Project%20Group%203.pdf#page=19)

### 4. HDB launch price ranges for the BTO benchmark

To price a new flat we used HDB's **Price Range of HDB Flats Offered** collection. It gives launch offer ranges by financial year, town and flat type. The local file, [`data/bto.csv`](data/bto.csv), covers financial years 2008–2023 for selected towns. For Punggol's FY2023 4-room entry, the before-grant range of **S$318,000–S$429,000** gives a midpoint of **S$373,500**. Using the before-grant fields keeps the price estimate independent of the hypothetical couple's grant eligibility. [HDB Price Range of HDB Flats Offered](https://data.gov.sg/collections/177/view)

### 5. URA private transactions for the condo benchmarks

The slides attribute [`data/condo_2023.csv`](data/condo_2023.csv) to the Urban Redevelopment Authority. To locate a comparable series, start with URA's private residential transaction search and use 2023 transactions with recorded prices and floor areas for Punggol. URA also provides detailed transaction data through REALIS. The deck links URA's property data landing page, so the bundled CSV is the reference for the original selection. [Slides 20 and 33](CC0002%20Project%20Group%203.pdf#page=20) · [URA private residential property data](https://www.ura.gov.sg/property-data/private-residential-properties/) · [URA transaction search](https://eservice.ura.gov.sg/property-market-information/pmiResidentialTransactionSearch)

The saved file contains 1,615 transactions across five planning areas. The notebook filters on `Planning Area`, leaving 132 Punggol transactions, and uses `Transacted Price ($)` and `Area (SQM)`. The export has floor area but no room count. We use two area bands as proxies and take the median sale price in each band. In this snapshot both bands contain resale transactions for properties labelled Apartment or Condominium.

| Area band | Notebook label | Transactions | Median price |
| --- | --- | ---: | ---: |
| 60–84 m² | 3-room equivalent | 36 | S$1,110,000 |
| 85–120 m² | 4-room equivalent | 49 | S$1,438,000 |

### 6. References for costs and the affordability benchmark

- **Renovation.** We used the midpoints of ranges recorded from HomeMatch's commercial renovation guide to estimate S$51,300 for the BTO and S$50,350 for the smaller private unit. The ranges are hard-coded in the notebook and the online guide can update independently. [HomeMatch renovation guide and methodology](https://www.homematch.sg/renovation-guides/latest-average-renovation-cost-in-singapore#latest-average-renovation-costs-methodology)
- **Buyer's Stamp Duty (BSD).** The notebook applies IRAS's progressive residential brackets effective from 15 February 2023 to the modeled prices. It uses the purchase price as the duty base. [IRAS stamp duty rates](https://www.iras.gov.sg/quick-links/tax-rates/stamp-duty#heading923)
- **Total Debt Servicing Ratio (TDSR).** We use the 55% limit from MAS as a reference line for modeled payments relative to gross income, assuming zero other debt. A lender's assessment uses its prescribed qualifying rate and takes the borrower's other obligations into account. [MAS TDSR calculation](https://www.mas.gov.sg/regulation/explainers/tdsr-for-property-loans/calculating-tdsr)

## How the analysis works

**Part 1.** The notebook groups HDB resale transactions by project-defined town maturity, floor band and estimated remaining lease. It uses the monthly median transaction price for non-mature towns, mid-floor units and flats with at least 60 years remaining as a proxy for the value of a representative flat. It takes a hypothetical purchase in the first available month of 2005, 2010, 2015 or 2020, then compares the change in that median price with the interest accumulated on a 25-year loan at 75% loan-to-value (LTV). The gap depends on both purchase date and holding period. In the charts, appreciation ends above interest for all four starting years, but interest is higher in some earlier months. The chart compares two amounts in dollars and excludes costs needed to calculate a full investment return. The slides discuss cooling measures and new supply as possible context for the period of weaker prices. [Slides 6–15](CC0002%20Project%20Group%203.pdf#page=6)

**Part 2.** We start with the couple's preferred larger condo-sized unit. At 75% LTV, its modeled monthly repayment averages S$5,463.90, about 60% of the couple's estimated gross income. That exceeds the scenario's 55% reference line and is the reason we use the smaller private unit for the final comparison. The modeled monthly payment averages S$4,217.61 for that unit and S$1,525.01 for the BTO. Downpayment, BSD, renovation and 34 monthly payments from January 2023 through October 2025 total about S$500,249 and S$146,305 respectively. [Slides 17–23](CC0002%20Project%20Group%203.pdf#page=17)

The BTO figures use the notebook's original 90% LTV and constant 2.6% rate assumptions. HDB specifies an 80% LTV limit for applicable 2023 BTO applications, so the model understates the downpayment and overstates the mortgage principal relative to an 80% loan. It also starts payments for both options on the same timeline and simplifies BTO construction and payment milestones. The totals cover the data window and exclude items such as grants, CPF effects, maintenance, property tax and insurance. The affordability screen describes the modeled household and is separate from actual loan eligibility. [HDB Agreement for Lease and payment milestones](https://www.hdb.gov.sg/buying-a-flat/bto-sbf-and-open-booking-of-flats/process-for-buying-a-new-flat/sign-agreement-for-lease) · [MAS TDSR calculation](https://www.mas.gov.sg/regulation/explainers/tdsr-for-property-loans/calculating-tdsr)

## Reproduce the analysis

The original notebook used Python 3.13.7. From the repository root, create a virtual environment and install the pinned dependencies and a notebook interface.

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt jupyterlab
jupyter lab test.ipynb
```

Select the environment's Python kernel and run all cells from top to bottom. Part 2 reuses the monthly SORA series prepared in Part 1. The bundled CSVs are the analysis inputs. Fresh downloads can change coverage or layout, specifically the MAS export whose SORA section is read by row position.
