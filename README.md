# Seattle Airbnb Listing Analysis

**Data collected December 2025–September 2026**

[Open the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/natalie.liao/viz/Seattle-Airbnb-Keyword-Review-Count/1_1)

![Seattle Airbnb Tableau dashboard showing neighborhood prices, listing counts, AVG Price Per Bedroom, AVG Nightly Price by Guest Capacity, and frequent review terms](seattle-airbnb-dashboard.png)

## Project objective

I built this Tableau dashboard to help people planning a stay in Seattle decide where to book an Airbnb and what kind of listing to look for. Travelers can compare neighborhoods by how many listings they have and what those listings charge per night, then narrow their search by bedroom count and maximum guest capacity. The Review Keywords word cloud shows what previous guests often mention about their stays.

## What I found

- One-bedroom listings had a mean nightly price of about **$210**, compared with **$338** for two-bedroom listings and **$452** for three-bedroom listings in the dashboard's citywide view.
- Listings with nine bedrooms had a mean price of about **$547**, based on **two** listings with a recorded price. The ten-bedroom group contained **one** priced listing at **$1,730**. These small groups explain why the chart can move sharply at higher bedroom counts.
- The neighborhood box plots show how prices vary within each area. In the **Listings And Prices** bubble chart, each bubble represents a neighborhood group. Larger bubbles indicate more distinct listings, and darker bubbles indicate a higher median nightly price.
- **Small groups have more options across the city.** All 17 neighborhood groups had listings for 1–4 guests. Citywide, that group accounted for **6,262 listings (68%)**, compared with **3,000 (32%)** that could accommodate 5 or more. Small-group options ranged from **15 in Interbay** to **928 in Downtown**, among individually named groups.
- **Start with Central Area, Queen Anne, and West Seattle for larger groups.** Among individually named neighborhood groups, these had the most listings for 5 or more guests, with **332**, **313**, and **268**, respectively. The combined **Other neighborhoods** category had **593**. Mean nightly prices also rose from about **$192** for listings accommodating up to 2 guests to **$570** for listings accommodating up to 8.
- **$200–$500 per night is a useful starting range.** Across all 13,468 records with a price, the mean was **$314**, the median was **$251**, and **50.3%** were between **$200 and $500**. The neighborhood mean fell within that range in **16 of 17 groups**. University District was the exception at about **$178**.
- **Higher mean prices appear outside downtown, too.** Queen Anne averaged **$389** and Downtown averaged **$351**. Seattle Center and the Space Needle are in Lower Queen Anne, and Downtown offers access to Pike Place Market and the waterfront. These are useful location details for travelers. The price comparisons alone cannot establish how much attractions, convenience, or transit contribute to the difference.
- **Seward Park illustrates why the median matters.** This southeast Seattle neighborhood had the highest mean nightly price at **$415**, while its median was **$257**. One **$8,000** price record raised the mean from about **$352** to **$415**. The area offers access to Lake Washington and park trails, and the price data show a more direct explanation for the high mean.
- **The review cloud highlights common positive words.** Terms such as *great*, *clean*, and *comfortable* stand out. The word cloud ranks keywords by frequency, so a less common complaint may be absent and a word's meaning can depend on the sentence around it. Travelers can look up full reviews on the Airbnb listing pages for the topics they care about.

## How to explore the dashboard

1. **Choose an area and budget.** Start with **Price Per Neighborhood**. Check **Listings And Prices** for distinct listing counts and median nightly prices, then use **Price By Neighborhood** to see how widely prices vary within each area.
2. **Check what fits your group.** Use **AVG Price Per Bedroom** to compare prices by bedroom count. Hover over a bar to see the mean price and distinct listing count. Use **AVG Nightly Price by Guest Capacity** to compare prices for listings that can accommodate your group.
3. **Decide what matters most to you.** Use **Review Keywords** to see what guests often mention. As you compare listings, focus on what matters for your trip, such as convenient transportation, a comfortable stay, or nearby attractions.

### Example for four travelers with a $300 nightly budget

Start with the **4 guests** point in **AVG Nightly Price by Guest Capacity**. Compare prices and listing counts across neighborhoods to decide where to search. If you want to reach restaurants, attractions, or transit on foot, select **WALK** in **Review Keywords**. Hover over a neighborhood on the map and check the **Reviews** column to see how many reviews in each area mention walking.

The dashboard shows keyword mentions and review counts. A mention can describe either a short, convenient walk or a long one. Check the full reviews on Airbnb for details about the listings you are considering.

## Data and methods

I used Seattle listings and guest reviews from [Inside Airbnb Get the Data](https://insideairbnb.com/get-the-data/). The project combines four Seattle snapshots from December 2025, March 2026, June 2026, and September 2026. The September snapshot is available as [detailed listings](https://data.insideairbnb.com/united-states/wa/seattle/2026-09-20/data/listings.csv.gz) and [detailed reviews](https://data.insideairbnb.com/united-states/wa/seattle/2026-09-20/data/reviews.csv.gz).

The source listings were collected from **December 28, 2025 to September 22, 2026**. I reduced the Seattle listings CSV from **90 columns to 10**, keeping the listing ID, location, price, bedrooms, maximum guests, room type, and rating fields. The original file contains **26,396 records and 9,262 distinct listing IDs**. For the guest-capacity counts in Findings, I used the original listing ID and assigned each listing to the neighborhood and guest capacity recorded on its latest scrape date. The price summaries use records with a listed price. A listing can appear in multiple rows, so those summaries give each priced record equal weight. In Tableau, the listing-count views use a distinct count of listing IDs. I used Python to extract keywords from the `comments` column in `2026-reviews.csv` and count how often they appeared. Tableau uses those counts to size the words in the **Review Keywords** word cloud.

The dashboard describes advertised nightly prices in this dataset. Use the sample counts when comparing small groups.
