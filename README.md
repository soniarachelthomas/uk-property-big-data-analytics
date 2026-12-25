# Big Data-Driven Property Valuation and Occupancy Risk Prediction for UK REITs

A group academic project using Apache Spark and PySpark. This repository presents my individual contribution.

📓 **[View my portfolio notebook](uk_property_big_data_portfolio.ipynb)**

## Project Overview

The project uses UK Price Paid data, with over 11 million property transaction records from England and Wales (2015–2025). The title above is the group project's title; my tasks focus on SQL reporting and Spark performance, not predictive modelling.

## My Contributions and Results

| Task | What I did | Result |
|---|---|---|
| **SQL Window Reporting** | Ranked property types and calculated running totals | Detached homes ranked first by mean price every year |
| **Partition Balance** | Compared original and repartitioned data | Repartitioning raised mean time from 1.366 s to 11.209 s |
| **Shuffle Partition Settings** | Tested 4, 16 and 200 partitions | 4 was fastest in the recorded run (23.136 s) |
| **Partitioned Parquet Storage** | Compared layouts over five trials | Mean query time was 21.57% lower when partitioned by year |

*Timings come from Google Colab and will vary between environments.*

## Technologies

Python · Apache Spark · PySpark · Spark SQL · Parquet · Matplotlib · Google Colab

## Dataset

[UK Price Paid Dataset (Hugging Face)](https://huggingface.co/datasets/tylerxyooj/uk-price-paid). The data is not stored in this repository.

Contains HM Land Registry data © Crown copyright and database right. Licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

## Academic Information

MSc Cloud Computing, University of East London · CN7031 Big Data Analytics · 2026–2027
