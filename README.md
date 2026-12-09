# NZ Electricity Generation: How Renewable Is the Grid?

A Power BI analysis of New Zealand's half-hourly electricity generation from January 2025 to October 2026, using open data from the Electricity Authority.

**Question:** How renewable was New Zealand's electricity over this period, and when does the share go up or down?

**Short answer:** About 91% of the electricity put into the grid came from renewable sources. Hydro is the biggest source. The share swings a lot, from about 78% in March 2025 to about 98% in late 2026.

![Overview page](images/01-overview.jpg)

## Headline numbers

- Total generation: about 75,710 GWh (22 months)
- Renewable generation: about 69,120 GWh
- Renewable share: 91.29%
- Average generation: about 113 GWh a day

## What I found

**1. The lowest month was March 2025, and gas and coal filled the gap.**
Renewable share fell to about 78%. Hydro was still the biggest source, but it was lower than in later months (roughly 1,400 GWh, compared with more than 2,000 GWh in October 2025), and gas and coal made up most of the difference. I can't tell from this data why hydro was lower. A dry spell is one possible reason, but I would need rainfall or lake level data to check.

**2. Renewable share was higher in 2026 than in the same months of 2025.**
For example, March went from about 78% to about 91%. I wouldn't call it a trend yet, because 22 months is short and the share moves by ten points or more within a year.

**3. Wind and hydro have different daily shapes.**
Hydro changes the most through the day: lowest in the early hours, with peaks around 8am and 6pm. That matches when people use the most electricity, so hydro is probably following demand, though the data doesn't prove it. Wind is almost flat at about 0.45 GWh in every hour. This is an average over the whole period. Wind output changes a lot from day to day with the weather, and an average by hour hides that.

![Daily shape by fuel](images/02-daily-shape.jpg)

**4. Spring has the highest renewable share and autumn the lowest.**
About 96% in spring, about 92 to 93% in summer, about 92% in winter and about 86% in autumn. I didn't find a clear difference between summer and winter. The autumn dip appears in both years but with only two autumns, I can't separate a seasonal pattern from other effects.

![Renewable share by season](images/03-seasons.jpg)

**5. Solar is small but growing, and it peaks in the middle of the day.**
It is strongest from about 10am to 3pm, and higher in spring and summer. Its daily total was at least about 50% higher in every month of 2026 than in the same month of 2025. Even so, it was under 1% of all generation over the whole period.

![Solar by hour and month](images/04-solar-heatmap.jpg)

## Data

- **Source:** Electricity Authority, EMI wholesale datasets, "Generation output by plant" (emi.ea.govt.nz, under Wholesale, Datasets, Generation).
- **Coverage:** monthly files, January 2025 to October 2026. Downloaded on [date].
- **Layout:** one row per plant per day, with the half-hours of the day spread across columns (TP1 to TP48), in kilowatt hours. TP1 is 00:00 to 00:30, TP2 is 00:30 to 01:00, and so on. On the day clocks go back there are two extra periods.

The raw data files are not included in this repository. To rebuild the report, download the monthly files from the EMI site and put them in one folder. [Check the EMI terms of use before adding any data files here.]

## Method

1. Combined the monthly files into one table in Power Query.
2. Unpivoted the TP columns, so each row is one plant in one half-hour.
3. Cleaned the fuel codes. Several fuels had two spellings (for example HYD and HYDRO), so I made them uppercase and mapped them to one fuel name.
4. Built a small fuel table that puts each fuel into a group, Renewable or Non-renewable.
5. Added a date table with month, weekday and season (summer is December to February).
6. Wrote four measures: Total GWh, Renewable GWh, Renewable % and Average GWh per day.
7. Built two report pages: the overall picture, and patterns by hour, month and season.

## Definitions

- **Renewable:** hydro, wind, geothermal, solar and wood. Wood is a judgement call: [state what you chose and why].
- **Non-renewable:** gas, coal and diesel.
- **Unclear:** one fuel code, ELE, which I couldn't identify. [State what you found about it.]
- **Renewable %:** renewable generation divided by total generation.
- **Hour:** the hour of the day a half-hour starts in. Hour 12 means 12:00 to 12:59.

## Limitations

- This is generation put into the grid. Smaller local generation such as rooftop solar is in a separate EMI dataset, so solar is probably understated.
- The values are estimated by matching metered grid injections to known plants, not measured at each plant.
- It covers supply only. There is no demand, price or emissions data.
- Each season has only one or two examples.
- The ELE fuel code is unidentified, so its share is uncertain.
- Some charts don't start at zero. The renewable share chart starts near 77%, which makes swings look larger than they would on a full scale.
- The EMI site says this data series will be replaced at some point, so future files may look different.

## What I would do next

- Add electricity demand, to see whether the lowest months are also the highest-demand months.
- Add hydro lake levels or rainfall, to test the idea about the dry spell in early 2025.
- Extend the data back several years, to see whether the autumn dip repeats.
- Check which solar plants appear in the 2026 files.
- Chart wind output day by day, to show how much it varies with the weather.

## Files

```
README.md
report/NZ_Electricity_Generation_Report.pdf
images/
powerbi/NZ_Electricity_Generation.pbix
```

## Tools

Power BI Desktop, Power Query and DAX.

## About

Built by [Krishna Tamakuwala](https://krishnatamakuwala.com). 