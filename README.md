# 🚲 Toronto Bike Share Analytics

Updated: 2026-12-01 02:28 (Toronto Time)

## 🖥️ Live Dashboard
View the interactive dashboard with the full history of bike availability: [https://bryanpaget.github.io/toronto-bikeshare/](https://bryanpaget.github.io/toronto-bikeshare/)

## 📊 System Overview
| Metric | Value | Change |
|--------|-------|--------|
| **Total bikes available** | 7,932 | -108 |
| **Total docks available** | 11,697 | +150 |
| **System utilization rate** | 40.4% | -0.6% |
| **Active stations** | 1078/1078 (100%) | +4 |
| **Average bikes per station** | 7.4 | -0 |
| **Median station capacity** | 17 | - |
| **Empty stations** | 192 (17.8%) | +28 |
| **Full stations** | 64 (5.9%) | +5 |

## 🏆 Top 10 Stations by Bike Availability
| Station | Bikes Available | Capacity |
|---------|-----------------|----------|
| Humber Bay Shores Park / Marine Parade Dr | 61 | 63 |
| Toronto Inukshuk Park | 59 | 87 |
| King St E / Church St | 51 | 55 |
| Atlantic Ave / Liberty St | 49 | 59 |
| Queens Quay E / Lower Jarvis St  | 46 | 48 |
| Bay St / Albert St | 43 | 63 |
| Woodbine Ave / Lake Shore Blvd E | 42 | 43 |
| 144 Harrison St | 41 | 51 |
| Temperance St Station | 40 | 55 |
| Alton Ave / Dundas St E (Greenwood Park) | 40 | 42 |

## 🏆 Top 10 Stations by Dock Availability
| Station | Docks Available | Capacity |
|---------|-----------------|----------|
| Simcoe St / Pullan Pl | 57 | 79 |
| Wellington St W / Bay St | 44 | 55 |
| Bloor St W / Manning Ave - SMART | 40 | 42 |
| Bay St / Dundas St W | 40 | 55 |
| Kewbeach Ave / Kenilworth Ave | 39 | 61 |
| Bathurst St / Dundas St W | 38 | 41 |
| Huron St / Harbord St | 38 | 39 |
| Cherry Beach | 38 | 49 |
| Spadina Ave / Harbord St - SMART | 36 | 36 |
| St. George St / Willcocks St | 35 | 35 |

## 📊 Station Status Distribution
| Status     | Number of Stations |
|------------|-------------------:|
| Empty      | 192 |
| Full       | 63 |
| Available  | 823 |

## 📍 Bike Locations
![Bike Locations](docs/plots/location_plot.png)

## 📈 Bike Availability Distribution
![Availability Distribution](docs/plots/availability_dist.png)

## 📈 Historical Trends
### Bike and Dock Availability
![Bike and Dock Trend](docs/plots/time_series/bike_dock_trend.png)

### System Utilization Rate
![Utilization Trend](docs/plots/time_series/utilization_trend.png)

## 📊 Sampling Methodology
The data is collected from the Toronto Bike Share GBFS API at a single point in time. This provides a snapshot of the system but may not capture temporal variations.

### Key Metrics Explained
1. **Utilization Rate**: The proportion of total bike slots that are occupied by bikes:
   $$\text{Utilization Rate} = \frac{\text{Total Bikes}}{\text{Total Bikes} + \text{Total Docks}} \times 100\%$$

2. **Station Status Classification**:
   - **Empty**: $\text{bikes} = 0$
   - **Full**: $\text{docks} = 0$
   - **Available**: $\text{bikes} > 0$ and $\text{docks} > 0$

### Statistical Notes
- The distribution of bikes across stations follows a right-skewed distribution
- The mean availability is 35.6% with a standard deviation of 32.5%
- The system is currently operating at 40% capacity

## ℹ️ Data Source
Data is sourced from the [Toronto Bike Share GBFS API](https://tor.publicbikesystem.net/ube/gbfs/v1/en/station_status)

## 🚴 About Bike Share Toronto
Bike Share Toronto is the city's public bike share system, owned and operated by the Toronto Parking Authority. It launched in May 2011 as Bixi Toronto with about 1,000 bikes and 80 stations, and was rebranded as Bike Share Toronto when the Toronto Parking Authority took over operations in 2014. Today it has grown to more than 1,000 stations and 10,000+ bikes (including roughly 2,100 electric bikes) across the city.

The system has expanded rapidly alongside the city's cycling network. Annual ridership grew from about 2.9 million trips in 2020 to 5.7 million in 2023, 7.0 million in 2024, and a record 7.8 million trips in 2025 — with continued growth expected in 2026 as more e-bikes, charging docks, and stations are added.

The city's 2030 Growth Strategy (Ride More, Connect More) lays out a roadmap for roughly doubling the network, integrating bike share more closely with transit, and expanding into underserved neighbourhoods. Equity programs such as the Reduced Fare Pass make the system more affordable, and expansion priorities are informed by research on how to make bike share reach more residents in lower-income areas.

- Official site: [bikesharetoronto.com](https://bikesharetoronto.com/)
- Overview & history: [Wikipedia - Bike Share Toronto](https://en.wikipedia.org/wiki/Bike_Share_Toronto)
- City of Toronto: [Toronto Parking Authority - 2030 Growth Strategy (PDF)](https://www.toronto.ca/legdocs/mmis/2025/pa/bgrd/backgroundfile-260875.pdf)

## 🚲 Bike Share Across Canada and the World
Toronto is part of a growing network of public bike share systems. Montreal's BIXI (2009) was the first modern public bike share in North America, and other major Canadian systems include Vancouver's Mobi by Shaw Go (2016) and Hamilton's bike share (2015). Internationally, the well-known systems include Paris' Vélib', London's Santander Cycles, New York's Citi Bike, and Washington D.C.'s Capital Bikeshare. Hundreds of cities worldwide now operate docked or dockless bike share programs as part of their urban mobility toolkit.

## 🌍 Why Bike Share Matters for Cities
Bike share systems deliver a broad set of benefits for cities and their residents:
1. **First- and last-mile connections**: Bike share fills the gap between transit stops (GO, TTC,    and regional rail) and people's homes, workplaces, and errands, extending the reach of public    transit without large capital investment.
2. **Less congestion**: Short car trips can be replaced by bikes, easing road congestion. Research    on Washington D.C.'s Capital Bikeshare estimated it reduced neighbourhood-level traffic    congestion by up to 4% (Hamilton & Wichman, 2018).
3. **Health benefits**: Bike share encourages everyday physical activity. A study of European    bike share systems estimated that, if all bike share trips replaced car trips, up to 73    deaths could be prevented each year across those cities — and benefits outweigh risks in    every scenario considered (Otero, Nieuwenhuijsen & Rojas-Rueda, 2018).
4. **Lower emissions**: Replacing car trips reduces greenhouse gas emissions and local air    pollution, supporting municipal climate and Vision Zero goals.
5. **Equitable, affordable mobility**: At low cost, bike share provides flexible mobility to    residents who may not own a bike or a car, and targeted pricing and station placement can    address transportation inequity in lower-income neighbourhoods (see TMU research below).
6. **Efficient use of public space**: A single bike lane or docked station moves many more    people per hour than the equivalent car parking, making better use of valuable street space.

## 📚 Research & Further Reading
- **Health impacts of bike share** — Otero, I., Nieuwenhuijsen, M.J. & Rojas-Rueda, D. (2018).   *Health impacts of bike sharing systems in Europe*. Environment International, 115, 387-394.   [https://doi.org/10.1016/j.envint.2018.04.014](https://doi.org/10.1016/j.envint.2018.04.014)
- **Congestion reduction** — Hamilton, T.L. & Wichman, C.J. (2018). *Bicycle infrastructure and   traffic congestion: Evidence from DC's Capital Bikeshare*. Journal of Environmental Economics   and Management, 87, 72-93. [https://doi.org/10.1016/j.jeem.2017.03.007](https://doi.org/10.1016/j.jeem.2017.03.007)
- **Review of the bike share literature** — Fishman, E., Washington, S. & Haworth, N. (2013).   *Bike Share: A Synthesis of the Literature*. Transport Reviews, 33(2), 148-165.   [https://doi.org/10.1080/01441647.2013.775612](https://doi.org/10.1080/01441647.2013.775612)
- **Equity in Toronto's bike share** — Mekonnen, S. (2022). *A Plan for an Equitable Expansion of   Bike Share Toronto* (Toronto Metropolitan University).   [https://doi.org/10.32920/17329601](https://doi.org/10.32920/17329601)

## 🤝 Canadian Cycling & Urban Associations
- **Vélo Canada Bikes** — Canada's national cycling advocacy organization.   [https://velocanadabikes.org](https://velocanadabikes.org/)
- **Cycle Toronto** — Toronto's member-supported cycling advocacy charity, promotes safe cycling   across the city. [https://www.cycleto.ca](https://www.cycleto.ca/)
- **Share the Road Cycling Coalition** — Ontario-wide coalition working with municipalities on   cycling infrastructure and policy. [https://sharetheroad.ca](https://sharetheroad.ca/)
- **Transportation Association of Canada (TAC)** — National association producing guides and   standards for sustainable transportation and active mobility.   [https://www.tac-atc.ca](https://www.tac-atc.ca/en)
- **City of Toronto - Cycling** — City cycling network, maps, and programs.   [https://www.toronto.ca/cycling](https://www.toronto.ca/services-payments/streets-parking-transportation/cycling-in-toronto/)
- **Toronto Metropolitan University - School of Urban & Regional Planning / City Building** —   Research on urban mobility, transit, and city planning.   [https://www.torontomu.ca/city-building](https://www.torontomu.ca/city-building/)


## 📊 Predictive Analytics

Based on upcoming events and historical patterns, here are the predicted changes in bike demand:

### 📈 High Demand Predictions (Add Bikes)
| Station | Predicted Increase | Event Impact | Associated Event |
|---------|-------------------|--------------|------------------|
| Simcoe St / Pullan Pl | +30% | Sports Event | Police arrest, release 84 at Toronto event allegedly organized by terrorist entity |
| Humber Bay Shores Park / Marine Parade Dr | +28% | Sports Event | General prediction |
| Bay St / Albert St | +20% | Concert | Police arrest, release 84 at Toronto event allegedly organized by terrorist entity |
| Toronto Inukshuk Park | +15% | Art/Cultural Event | Police arrest, release 84 at Toronto event allegedly organized by terrorist entity |
| Kewbeach Ave / Kenilworth Ave | +12% | Art/Cultural Event | General prediction |

### 📉 No Low Demand Predictions
No stations are predicted to have significantly decreased demand based on upcoming events.

### 📅 Upcoming Events Influencing Predictions
| Event | Date | Description | Recommended Action |
|-------|------|-------------|-------------------|
| [Police arrest, release 84 at Toronto event allegedly organized by terrorist entity](https://www.narcity.com/toronto/police-arrest-84-at-event-linked-to-masar-badil) | 2026-12-01 | Toronto police said they arrested and then rele... | Increase bikes nearby |
| [American singer who botched O Canada redeems herself at Toronto Maple Leafs game](https://www.blogto.com/sports_play/2026/11/botched-anthem-singer-redeems-toronto-maple-leafs/) | 2026-12-02 | Do you believe in second chances? The Toronto M... | Increase bikes nearby |
| [Jazz Chisholm Jr. was already on his way to Toronto when the Blue Jays came calling](https://www.blogto.com/sports_play/2026/11/jazz-chisholm-jr-toronto-blue-jays-called/) | 2026-12-01 | It was never the plan for the Toronto Blue Jays... | Increase bikes nearby |
| [The cast of 'Heated Rivalry' just had dinner at this Toronto restaurant](https://www.blogto.com/eat_drink/2026/11/cast-heated-rivalry-toronto-restaurant/) | 2026-12-01 | It's no secret that Crave original phenomenon "... | Increase bikes nearby |
| [Thoughtful Toronto gifts for the person who is impossible to shop for](https://www.blogto.com/fashion_style/2026/11/toronto-gift-guide-impossible-to-shop/) | 2026-12-01 | There's always that one person who is nearly im... | Increase bikes nearby |

*Last updated: 2026-12-01 07:30 (Toronto Time)*
*Model confidence: Based on historical patterns and upcoming events from multiple RSS feeds (Narcity Toronto, View The Vibe, YYZ Deals).*
*Events analyzed: Police arrest, release 84 at Toronto event allegedly organized by terrorist entity, American singer who botched O Canada redeems herself at Toronto Maple Leafs game, Jazz Chisholm Jr. was already on his way to Toronto when the Blue Jays came calling.... Stations near events receive adjusted predictions.*

