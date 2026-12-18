# Fruit Seasonality Data

When are fruits in season? This dataset lists seasons for 33 common fruits across four regions: the USA, the UK and Northern Europe, Mediterranean Europe, and South Asia (Pakistan).

It is the data behind the [FruitPath Fruit Seasonality Calendar](https://fruitpath.com/fruit-seasonality-calendar/), where you can filter by region and read a month-by-month list.

## File

`fruit-seasonality.csv` — one row per fruit.

| Column | Meaning |
|---|---|
| `fruit` | Fruit name |
| `usa` | Season in the USA (seasons) |
| `uk_northern_europe_uk_grown` | Months when UK-grown fruit is available. "Imported" means no significant local season |
| `mediterranean_europe` | Season in Mediterranean Europe (seasons) |
| `pakistan_months` | Months in season in Pakistan |
| `pakistan_notes` | Growing areas or notes for Pakistan |

Empty cells mean no significant local season or no data.

## Sources

- USA: USDA SNAP-Ed seasonal produce guide
- UK and Northern Europe: British Dietetic Association and Vegetarian Society, UK-grown months
- Mediterranean Europe: European Commission fruit and vegetable calendar (Mediterranean zone)
- Pakistan: Trade Development Authority of Pakistan (TDAP) for mangoes; other months compiled by FruitPath and still being verified

Seasons shift with weather, variety and growing area. Use this as a guide, not a guarantee.

## License

Licensed under [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt the data, including commercially, if you give credit: "FruitPath (fruitpath.com)" with a link to the [calendar page](https://fruitpath.com/fruit-seasonality-calendar/).

## Corrections

Spotted a wrong month or a missing fruit? Open an issue in this repository.
