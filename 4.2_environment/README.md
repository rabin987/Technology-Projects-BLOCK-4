
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** google
- **One digital platform** Netflix

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
Data centres and digital platforms contribute to environmental pressures through electricity consumption, greenhouse gas emissions and water use. This report examines Google's data-centre operations and Netflix's digital streaming platform.

Google: Google's 2026 Environmental Report highlights substantial investment in clean energy, but the continued growth of computing demand creates challenges for reducing the environmental impact of its data centres. In 2025, Google contracted more than 12 GW of additional clean energy. Its most important improvement should be to increase hourly, region-specific clean electricity matching, because annual renewable-energy purchases do not necessarily mean that electricity is clean when and where data centres consume it.

Netflix: Netflix reports progress towards renewable electricity and emissions reduction, but its wider value chain remains a significant source of emissions. Its most important improvement should be to optimise video delivery and background computing according to electricity-grid carbon intensity, reducing emissions without compromising streaming quality.

---

## 2) Case A — Data‑centre operator: Google

### 2.1 What they report
Google's 2026 Environmental Report covers its environmental performance during 2025. The following are its main quantitative findings:

Energy and electricity

Google contracted more than 12 GW of additional clean energy during 2025 through power purchase agreements, energy storage agreements and environmental attribute certificates. 

Google's total electricity consumption increased substantially, with approximately 43 TWh of global renewable electricity matching shown for 2025 in its electricity reporting. This illustrates the scale of electricity demand associated with its operations. 

Google's average carbon-free energy (CFE) matching is assessed hourly, rather than relying exclusively on annual renewable-energy purchases.

Carbon emissions

Scope 1 emissions (direct emissions from sources such as backup generators, natural gas and refrigerant leakage) were approximately 86,100 tonnes CO₂e in 2025.

Scope 2 market-based emissions (purchased electricity and other indirect energy) were approximately 2.815 million tonnes CO₂e. 

Scope 2 location-based emissions were approximately 15.149 million tonnes CO₂e. 

Google's ambition-based Scope 3 emissions were approximately 11.6 million tonnes CO₂e, mainly associated with its supply chain and equipment.
The difference between Scope 2 figures demonstrates how renewable electricity contracts affect reported emissions. Scope 3 is particularly important because manufacturing hardware and purchasing equipment also contribute to Google's environmental footprint.

Water consumption

Google data centres consumed approximately 10,523 million US gallons of water in 2025. 

Total water consumption across data centres, offices and other facilities reached 10,869 million gallons.

Google replenished approximately 7.7 billion gallons, equivalent to around 78% of its total freshwater consumption in 2025. 

Its water stewardship programme included 165 projects across 97 watersheds. 

Google recognises that water availability varies between locations and uses local water-risk assessments to inform data-centre design and cooling decisions. However, replenishment should not be interpreted as eliminating the environmental impact of water consumption in individual communities. 
### 2.2 LB vs MB in practice (2–4 sentences)
Location-based (LB) emissions calculate electricity-related emissions using the average carbon intensity of the electricity grid physically supplying a data centre. Market-based (MB) emissions account for contractual arrangements, such as renewable energy certificates and power purchase agreements. Therefore, MB emissions can be significantly lower than LB emissions, as demonstrated by Google's 2025 figures. LB is particularly useful for engineering decisions because it identifies the actual emissions associated with operating in a particular region, helping organisations choose cleaner grids and lower-carbon operating periods.

Google Cloud's Carbon Footprint tool provides both LB and MB emissions, broken down by cloud project, service, region and month. This allows customers to examine the environmental consequences of their cloud usage and identify opportunities to reduce emissions.

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
Google faces a challenge when choosing locations for new data centres because the cheapest or most convenient locations are not necessarily the cleanest or most environmentally appropriate. Locating facilities close to users reduces latency and network transmission requirements, but the local electricity grid may have a high carbon intensity. Conversely, a region with abundant renewable electricity may be further from users, creating additional network requirements. Therefore, operators must balance latency, grid emissions, electricity availability and infrastructure costs.

Water consumption creates another significant challenge. Evaporative cooling can reduce electricity requirements because water removes heat efficiently, but it consumes freshwater through evaporation. Air-cooled systems generally reduce direct water consumption but can require more electricity, particularly in hot climates. Liquid cooling can also support high-density computing, although its overall water impact depends on the cooling system design. The International Energy Agency reports that approximately 30% of existing and planned global data-centre capacity is located in areas experiencing high water stress. 

Another concern is seasonal water demand. Hot weather increases cooling requirements, potentially creating peak-day water consumption precisely when local communities are experiencing water shortages. Google should therefore assess both annual water consumption and maximum daily demand when selecting and operating sites.
## 3) Case B — Digital platform: Netflix

### 3.1 What’s public (policies, metrics)
Netflix publishes an annual Environmental, Social and Governance (ESG) Report. Its 2025 report, published in 2026, provides information about its operational emissions, renewable electricity purchases and digital infrastructure.

The main findings include:

Purchased electricity: Netflix purchased 168,425 MWh of grid electricity in 2025, compared with 158,039 MWh in 2024. 

Renewable electricity: Netflix reported matching 100% of its global electricity consumption with renewable electricity in 2025.

Scope 1: Direct emissions were 38,379 tonnes CO₂e in 2025.

Scope 2: Market-based emissions were 160 tonnes CO₂e, compared with location-based emissions of 41,284 tonnes CO₂e. 

Scope 3: Market-based emissions reached approximately 1,053,697 tonnes CO₂e in 2025. Location-based Scope 3 emissions were approximately 1,294,244 tonnes CO₂e. 

Netflix has a science-based Scope 3 target to reduce emissions intensity by 55% per US dollar of value added by 2030, against its target baseline. Its 2025 report indicates that Scope 3 emissions still account for over 90% of its overall greenhouse gas footprint. The largest sources include purchased goods and services, business travel and capital goods.

Netflix also works with Amazon Web Services (AWS) for cloud computing and storage. It reports that the electricity supporting its cloud computing requirements was 99% carbon-free in 2025, reflecting AWS's clean-energy procurement and efficiency initiatives.
### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
Netflix's main digital workload is video streaming, supported by cloud computing, content storage, video encoding and content delivery networks (CDNs). Streaming requires substantial infrastructure to distribute video efficiently to millions of users. Netflix addresses this through its Open Connect programme, which places content delivery appliances within internet service provider (ISP) networks. This reduces the distance video data must travel and helps avoid unnecessary network transmission. Netflix works with more than 1,000 ISP partners worldwide. 

A realistic improvement would be to introduce more carbon-aware scheduling for non-urgent workloads, such as video encoding, content analysis and background data processing. These activities could be moved towards regions and times when electricity has a lower location-based carbon intensity. Real-time streaming should remain prioritised to protect viewing quality and avoid buffering. This would reduce emissions without requiring customers to change their viewing habits. Netflix could also continue improving video compression so that equivalent picture quality requires less data transmission. Its existing Open Connect programme already demonstrates the potential of infrastructure efficiency.

### 3.3 Water awareness (3–5 sentences)
Netflix does not publish a separate global water consumption or WUE figure for its streaming infrastructure in its 2025 ESG report. This makes it difficult to establish the exact water footprint of its digital platform. However, Netflix relies on AWS for cloud computing and storage, meaning that water consumption associated with third-party data centres is relevant to its environmental impact. 

Data-centre cooling can require substantial water, particularly where evaporative cooling is used. The location of cloud infrastructure is therefore important because facilities in water-stressed regions may place additional pressure on local supplies. The IEA identifies both direct cooling and electricity generation as important contributors to data-centre-related water consumption. 

Netflix should report the estimated water footprint of its cloud and CDN infrastructure, including withdrawal, consumption, WUE and peak-day water demand. It should also disclose the proportion of its computing workloads hosted in water-stressed regions. These disclosures would make its environmental reporting more comprehensive.

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: Google should expand hourly, region-specific carbon reporting and use it to guide data-centre workload allocation. Non-urgent computing tasks should be scheduled when local electricity grids have lower carbon intensity, while latency-sensitive services remain close to users. Google should also publish more detailed site-level WUE and peak-day water consumption figures. This would allow local communities and infrastructure planners to assess water risks more accurately and encourage investment in alternative cooling technologies where freshwater is scarce. 
- **For the platform**: 
Netflix should introduce a carbon-aware scheduling system for background computing, including video encoding, analytics and non-urgent cloud processing. These workloads could run in regions and time periods with cleaner electricity without affecting real-time streaming performance. Netflix should also continue improving video compression and local content caching through Open Connect, reducing unnecessary data transmission while maintaining picture quality. Finally, it should work with AWS to publish more detailed information about the electricity and water footprints of its cloud infrastructure, including regional water consumption and cooling methods.

## References (numbered list with links)
1. Google (2026). 2026 Environmental Report – Environmental Performance for 2025. 
2. Netflix (2026). 2025 Environmental, Social and Governance Report. Covers Netflix's environmental targets, electricity consumption and greenhouse gas emissions.

## Optional appendix (delete if unused)
- **Figure A1**:: Electricity carbon intensity vs time in two regions.

- **Data extraction notes**:
- Google's energy, emissions and water figures should be taken from its 2026 Environmental Report, covering 2025.
- Google's electricity consumption should be separated into total company consumption and data-centre consumption.
- Scope 2 emissions should be recorded using both location-based and market-based methods.
- Google's water consumption should be distinguished from water replenishment.
- Netflix's emissions and electricity figures should be extracted from its 2025 ESG Report.
- Netflix does not publish a complete standalone water footprint for its streaming infrastructure. This is identified as a reporting gap.
- The carbon-intensity chart above uses illustrative values, not actual measurements.
- Energy is measured in MWh or TWh, greenhouse gas emissions in tonnes of CO₂e, and water in litres or gallons.
- **Glossary (one‑liners)**:
Term

Definition

LB

Location-based emissions: emissions calculated using the average carbon intensity of the local electricity grid.

MB

Market-based emissions: emissions calculated using contractual electricity purchases and renewable energy certificates.

WUE

Water Usage Effectiveness: water consumed by a data centre divided by IT equipment energy consumption, measured in litres/kWh.

Scope 1

Direct emissions from sources owned or controlled by a company.

Scope 2

Indirect emissions from purchased electricity, heating and cooling.

Scope 3

Other indirect emissions across the company's value chain, including suppliers, manufacturing and transportation.

CFE

Carbon-free energy, electricity generated without direct carbon emissions.

PPA

Power Purchase Agreement, a contract to purchase electricity from an energy generator.



---

### Formatting hints (delete after drafting)
- Short paragraphs and bullet points improve readability.
- Electricity is measured in MWh or TWh.
- Greenhouse gas emissions are measured in tonnes of CO₂e.
- Carbon intensity is measured in gCO₂e/kWh.
- Water consumption is measured in litres or gallons.
- Location-based emissions are prioritised for regional comparisons.
- Market-based emissions are included to explain electricity procurement.
- Every factual statistic should have a numbered reference.
