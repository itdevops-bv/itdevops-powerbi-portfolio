# European Energy Intelligence Dashboard

**Power BI | DAX | Data Analytics | Energy Intelligence**

An interactive Power BI dashboard analysing historical primary energy consumption across 29 European countries over the common reporting period **1990–2024**.

The project focuses on long-term energy trends, country benchmarking and interactive data exploration.

Developed as part of the **ItDevOPS bv Power BI & Data Analytics Portfolio**.

---

## Dashboard Preview

![European Energy Intelligence Dashboard](Energy-dashboard.png)

---

## Project Overview

The dashboard transforms historical European energy data into an interactive analytical report.

It enables users to explore energy consumption trends, identify the largest historical energy consumers and compare consumption patterns between countries.

A data quality assessment was performed to establish a consistent reporting period across all 29 countries, enabling more meaningful historical comparisons.

### Key Features

- Historical primary energy consumption across 29 European countries
- Validated common reporting period (1990–2024)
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
| Historical Primary Energy Consumption | Cumulative energy consumption across the selected countries for 1990–2024 |
| Countries Covered | Number of countries included in the current selection |

### Dynamic KPI Examples

| Country Selection | Energy Consumption |
|---|---|
| All Countries | 732K TWh |
| Belgium | 25K TWh |
| Germany | 135K TWh |

All values represent cumulative primary energy consumption over the common reporting period **1990–2024 (35 years)**.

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

The measure calculates primary energy consumption within the active filter context, including the report's 1990–2024 page filter.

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

The original measure remains numeric, while the display measure handles dynamic formatting.

---

## Data Source & Methodology

**Source:** [Our World in Data - Energy Dataset](https://github.com/owid/energy-data)

The dashboard uses historical energy data from Our World in Data (OWID), focusing on the `primary_energy_consumption` indicator, expressed in terawatt-hours (TWh).

The analysis covers 29 European countries over the common reporting period **1990–2024**.

### Measurement Units

| Unit | Meaning |
|---|---|
| K | Thousand (1,000) |
| M | Million (1,000,000) |
| TWh | Terawatt-hour (1 billion kWh) |

### Methodology

- All 29 countries are compared over the same 35-year period (1990–2024).
- Historical KPIs and country rankings represent cumulative primary energy consumption over this period.
- Annual trend charts display consumption per reporting year.
- Country-level filtering enables interactive analysis while preserving European benchmarking.

### Data Quality & Validation

A data quality assessment was performed to verify historical reporting periods and identify missing annual observations.

**Validation results:**

| Historical Data Availability | Countries |
|---|---:|
| 1965–2024 | 24 |
| 1985–2024 | 3 |
| 1990–2024 | 2 |
| **Total** | **29** |

**Common reporting period:** 1990–2024 (35 years)

**Missing annual observations within the common period:** 0

The dashboard applies the validated common reporting period to ensure consistent historical comparisons.

### Data Limitations

Our World in Data has introduced an updated primary energy methodology.

Figures from the legacy dataset are not directly comparable with figures calculated using the updated methodology.

The dashboard retains the methodology of its imported dataset to maintain consistency across visualisations.

---

## Skills Demonstrated

- Power BI dashboard development
- DAX measures and dynamic KPI formatting
- Interactive filtering and visual interactions
- Historical trend analysis
- Country benchmarking
- Data quality assessment and validation
- Data visualisation and reporting

---

## Created By

**ItDevOPS bv**

Power BI & Data Analytics Portfolio
