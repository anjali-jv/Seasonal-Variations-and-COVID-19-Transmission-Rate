**Project Overview**

This project investigates how seasonal variations affect the transmission rate (β) of COVID-19 in the United States. Using an SIR (Susceptible–Infectious–Removed) model with Euler’s method, the study estimates transmission rates across different seasons and compares them to identify key trends.

By analyzing data from The New York Times COVID-19 dataset and applying mathematical modeling, this project provides insights into how environmental and seasonal factors shape the spread of infectious diseases. The findings contribute to refining public health strategies and understanding transmission patterns relevant for managing future pandemics.

**Research Question**

How do seasonal variations in the U.S. affect the transmission rate of COVID-19?

**Methods**
- Data Source: The New York Times COVID-19 dataset (us.csv)

- Covers daily case and death counts across U.S. states, territories, and D.C.

**Modeling Approach**

- SIR model applied to U.S. population (N = 331,794,226 on Jan 1, 2021).

- Parameters:

  - Transmission rate (β) estimated from case/death data.

  - Recovery rate (ν) = 0.1 (10-day infectious period).

 - Euler’s Method used to approximate S(t), I(t), R(t).

- Seasonal variation analysis: Dec 2020 – Feb 2023, split into Spring, Summer, Fall, Winter.

**Data Processing**

- Cleaned for reporting delays and missing values.

- Removed approximated using deaths only (due to dataset limitations).

- Calculations performed in Excel, with formulas included in the Appendix.
