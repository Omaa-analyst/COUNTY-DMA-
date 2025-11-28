# COUNTY-DMA-

##Market Structure & Strategic Segmentation of U.S. Media Markets

Analysis of the DMA–FIPS county mapping dataset reveals that television audience size in the United States is highly concentrated, following a clear Power Law distribution. A small number of counties—primarily those belonging to the largest metro areas—command a disproportionate share of national TV households.

To understand market structure at a strategic level, K-Means clustering was applied using three core characteristics of each DMA:

Total_TV_Households (market size)

Num_Counties (geographic sprawl)

Num_States (cross-state complexity)

This segmentation uncovered four distinct market types, each with different advertising economics, operational burdens, and strategic opportunities. The finding supports a differentiated media strategy that prioritizes high-value metros while optimizing cost and mitigating regulatory risk in multi-state regions.

#Data Description and Methods
Component | Description

Data Source | DMA_FIPS_County_Mapping.csv (U.S. Census FIPS + Nielsen DMA definitions)
Key Metric | CNTYTVHH (County_TV_Households) — proxy for advertising reach and market value
Methods | Cleaning, aggregation by DMA, derivation of market-level metrics, exploratory distribution analysis, and K-Means clustering

#Why County_TV_Households?

County_TV_Households is a direct indicator of potential audience reach, making it one of the most important variables in U.S. media planning, especially for linear TV and multi-platform campaigns.

##Exploratory Findings
1. Audience Concentration — A Power Law Structure

The distribution of County_TV_Households per county shows severe positive skewness, matching a Power Law.

Insight:

A small number of high-density urban counties (e.g., those that make up the New York, Los Angeles, Dallas, Chicago DMAs) contribute a massive share of total audience reach.

Implication:

Attempting uniform national targeting across 3,000+ counties is economically inefficient.
A “whale-first” strategy—prioritizing the top counties—maximizes ROI in any mass-reach media plan.

2. Geographic Sprawl vs. Population Density

A scatterplot of Market Size (Total_Households) vs. County_Count reveals two fundamentally different market structures.

High-Density Giants

Large population

Relatively few counties

Examples: NYC, LA, Chicago

Meaning:
These DMAs generate massive advertising value within compact geographies.

Low-Density Sprawlers

Lower population concentration

DMAs with very large geographic footprint, sometimes 50–100+ counties

Examples: certain Midwest and Mountain West DMAs

Meaning:
These markets require broader, less targeted media because population is physically spread across vast areas.

Advanced Analysis: DMA Market Segmentation (K-Means Clustering)

Clustering DMAs on market size, county sprawl, and multi-state complexity identified four strategic segments, each representing a different market opportunity.

##Cluster Summary
1. Giant Metros (Cluster A)

Characteristics

Highest Total_Households

High-density population

Frequently span multiple states
Strategic Focus:
Maximize premium spend. These markets justify high-CPM investment due to exceptional reach and concentration.

2. Multi-State Sprawlers (Cluster B)

Characteristics

Moderate market size

Very high County_Count

High State_Count (complex cross-jurisdiction spread)
Strategic Focus:
Risk mitigation.
Campaigns must use precise geo-fencing to avoid “waste coverage” in states where legal/regional offers do not apply.

3. Regional Hubs (Cluster C)

Characteristics

Solid audience base

Relatively compact geography

Mostly single-state
Strategic Focus:
Efficient scaling.
Ideal for regional campaigns, new market testing, and balanced media spend.

4. Rural Clusters (Cluster D)

Characteristics

Lowest Total_Households

Extremely high County_Count

Mostly rural, low-density areas
Strategic Focus:
Low-cost saturation.
Radio, billboards, and community media outperform digital or high-CPM TV here.

##Conclusion

This analysis demonstrates that U.S. media markets are structurally diverse, not simply “large vs. small.”
Audience size, geographic sprawl, and multi-state complexity combine to form four distinct DMA profiles, each requiring a tailored media strategy to maximize ROI.

A one-size-fits-all national plan is suboptimal; instead, an audience-weighted, cluster-driven approach allows for smarter allocation of budgets, better compliance, more efficient geographic reach, and higher overall impact.
