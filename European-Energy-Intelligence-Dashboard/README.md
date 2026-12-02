# European Energy Intelligence Dashboard

**Power BI | DAX | Data Analytics | Energy Intelligence**

An interactive Power BI dashboard analysing historical primary energy consumption across 29 European countries.

The project focuses on long-term energy trends, country benchmarking and interactive data exploration.

Developed as part of the **ItDevOPS bv Power BI & Data Analytics Portfolio**.

---

## Dashboard Preview

![European Energy Intelligence Dashboard](./European%20Energy%20Intelligence%20Dashboard.png)

---

## Project Overview

The dashboard transforms historical European energy data into an interactive analytical report.

It enables users to explore energy consumption trends, identify the largest historical energy consumers and compare consumption patterns between countries.

### Key Features

- Historical primary energy consumption across 29 European countries
- Dynamic KPIs with automatic K/M formatting
- Interactive country selection
- Annual energy consumption trends
- Top 10 historical energy consumers
- Belgium, Germany and Netherlands benchmarking
- Custom visual interactions

---

## Key Metrics

| KPI | Description |
|---|---|
| Historical Primary Energy Consumption | Cumulative energy consumption across the selected countries and available years |
| Countries Covered | Number of countries included in the current selection |

### Dynamic KPI Examples

| Country Selection | Energy Consumption |
|---|---|
| All Countries | 1.17M TWh |
| Belgium | 38K TWh |
| Germany | 232K TWh |

A custom DAX measure automatically adjusts the KPI display between thousands (K) and millions (M).

---

## Interactive Features

The country slicer dynamically updates:

- Historical Primary Energy Consumption
- Countries Covered
- Annual Primary Energy Consumption Trend

The **Top 10 Historical Energy Consumers** and **Belgium vs Germany vs Netherlands** comparison remain independent of the slicer.

This preserves the European context while allowing country-specific analysis.

---

## Technical Implementation

**Technologies:** Power BI Desktop, Power Query, DAX

### DAX Measures

**Historical Energy Consumption**

```dax
European Historical Energy Use =
SUM('owid-energy-data'[primary_energy_consumption])
```

**Dynamic KPI Formatting**

```dax
European Energy KPI Display =
VAR EnergyValue = [European Historical Energy Use]
RETURN
    SWITCH(
        TRUE(),
        ISBLANK(EnergyValue), BLANK(),
        ABS(EnergyValue) >= 1000000,
            FORMAT(EnergyValue / 1000000, "0.00") & "M TWh",
        ABS(EnergyValue) >= 1000,
            FORMAT(EnergyValue / 1000, "0") & "K TWh",
        FORMAT(EnergyValue, "0.00") & " TWh"
    )
```

The original measure remains numeric, while the display measure handles formatting.

---

## Data Source & Methodology

**Source:** [Our World in Data - Energy Dataset](https://github.com/owid/energy-data)

The analysis uses the `primary_energy_consumption` field, expressed in terawatt-hours (TWh).

- **K:** Thousand
- **M:** Million
- **TWh:** Terawatt-hour (1 billion kWh)

Historical KPIs and country rankings represent cumulative energy consumption across available years.

Annual trend charts display consumption per reporting year.

**Data limitation:** Historical data availability may differ between countries. Cumulative country rankings should therefore be interpreted with consideration for differences in reporting periods. A common historical period has not yet been validated.

---

## Skillsment
- DAX measures and dynamic KPI formatting
- Interactive filtering and visual interactions
- Historical trend analysis
- Country benchmarking
- Data visualisation and reporting

---

## Created By

**ItDevOPS bv**

Power BI & Data Analytics Portfolio
