# AquaBio Luxembourg

A freshwater biodiversity project from Luxembourg’s 2026 Open Data × Biodiversity Hackathon. It uses national river and stream monitoring records for fish, macroinvertebrates, macrophytes, and phytobenthos to examine recorded taxon richness and identify sites for follow-up monitoring.

## Explore the project

| Location | Contents |
| --- | --- |
| [notebooks/](notebooks/) | Original [Colab notebook](notebooks/NEWGEOTECH.ipynb) with saved outputs, plus an earlier 2016–2024 notebook |
| [data/](data/) | Four original LU-SW-BIO monitoring CSVs and [source details](data/README.md) |
| [figures/](figures/) | Fish distribution and ecological attention figures for 2015–2025, plus earlier figures |
| [interactive_maps/](interactive_maps/) | Original Plotly maps and both versions of the ecological attention dashboard |
| [results/](results/) | Fish results, ecological attention findings recovered from notebook output, a filtered dashboard export, and earlier analysis tables |
| [presentation/](presentation/) | Original [final presentation PDF](presentation/Luxembourg_Fish_Diversity_Final.pdf) |

Download the interactive HTML files and open them in a browser. Basemap tiles may require internet access. Start with the [updated dashboard](interactive_maps/ecological_attention_2015_2025/AquaBio_Updated_Interactive_Dashboard.html).

## Research questions and methods

- **Fish distribution, 2015–2025.** How did recorded fish distribution and richness change? The analysis uses positive observations, excludes listed non-fish taxa, and compares 2015–2020 with 2021–2025 at stations with records in both periods. Distribution change is expressed in percentage points across comparable stations. Station richness comparisons use years with positive fish records.
- **Ecological attention, 2015–2025.** Which stations merit follow-up or more sampling? The analysis compares mean annual recorded taxon richness in the same two periods for each biological group. A station needs at least two observed years in each period for that group's comparison. The dashboard shows monitoring coverage and flags stations with recorded declines.
- **Earlier analysis, 2016–2024.** The notebook’s opening sections explore relationships between fish richness and other biological groups, as well as screening for potentially vulnerable sites and monitoring priorities. The earlier notebook, figures, and tables are retained under `earlier_2016_2024/`. Some earlier fish-monitoring richness measures include non-fish taxa.

## Findings from the saved analysis

- The fish analysis recorded **34 taxa** and fish presence at **191 stations**. Among **108 comparable stations**, mean recorded richness rose at **47**, fell at **38**, and stayed the same at **23**. [Original fish findings](results/fish_distribution_2015_2025/RQ1_findings.txt)
- The ecological attention analysis flagged **58 of 341 stations** for at least one warning, including **28** with warnings across multiple groups. **280 stations** were classified as having insufficient evidence under the project’s screening rules. [Findings recovered from the original notebook output](results/ecological_attention_2015_2025/Final_Ecological_Findings_recovered.txt)

The comparison periods differ in length, sampling effort and detectability can vary, and missing records cannot establish absence. The warning categories are exploratory. Changes in recorded richness alone cannot establish changes in population size or their causes.

## Run the notebook

1. Open `notebooks/NEWGEOTECH.ipynb` in Google Colab.
2. If imports are missing, upload `requirements.txt` to the Colab working directory and run `%pip install -r requirements.txt` in a new cell before the imports. The requirements cover the primary notebook’s imports and are unpinned apart from the Plotly minimum.
3. At the notebook’s upload prompt, select the four CSVs from `data/`. Run the cells in order. The geographical visualization also fetches boundary and river layers over the internet.
4. The fish and ecological attention sections write to `RQ1_2015_2025/` and `AquaBio_Final_4Groups_2015_2025/` in the Colab working directory. The repository preserves the recovered exports and saved notebook outputs. See the [recovery notes](results/README.md) for missing original exports.

## Team and attribution

- **Shubham Darekar**
- **Ridhima Lawane**
- **Mina Kim**

We developed AquaBio Luxembourg together during the 2026 Open Data × Biodiversity Hackathon. The team’s work included preparing freshwater monitoring data, analyzing recorded biodiversity, and presenting the findings through charts and interactive maps.

Thanks to the hackathon organizers and mentors, and to Luxembourg’s Administration de la gestion de l’eau for the monitoring data.

## Data licensing and publication

Luxembourg’s open-data portal lists the four included monitoring CSVs under **Creative Commons Zero (CC0)**. Each local CSV matches the corresponding published checksum. Confirm the team’s approval and any separate mapping or third-party terms before publishing shared code, slides, or visual exports. The dataset’s CC0 designation applies to the dataset. The team has yet to select a repository-wide license. [Official LU-SW-BIO dataset](https://data.public.lu/en/datasets/raw-monitoring-data-for-biological-quality-elements-in-luxembourg-rivers-and-streams/)
