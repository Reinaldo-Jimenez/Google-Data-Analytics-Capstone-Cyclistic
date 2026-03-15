# Google-Data-Analytics-Capstone-Cyclistic
Análisis estratégico de conversión de usuarios usando SQL y marcos de negocio

## Introduction

This project analyzes data from the Chicago bike-sharing system (Cyclistic) to understand the differences between casual riders and annual members.

The goal of the analysis is to identify patterns in how both types of users behave and to generate insights that could help convert casual riders into annual members.

This project follows the Google Data Analytics framework:

Ask → Prepare → Process → Analyze → Share → Act

---

## Ask

### Business Problem

Cyclistic wants to increase the number of annual memberships. To achieve this goal, the company needs to understand how casual riders and annual members use the bike-sharing service differently.

### Key Question

How do casual riders and annual members differ in their use of Cyclistic bikes?

---

## Prepare

### Data Source

The dataset used in this project comes from the Divvy bike-share system and is publicly available through Motivate International Inc.

The dataset contains millions of ride records including:

- ride start time
- ride end time
- start and end stations
- ride duration
- user type (casual or member)

---

## Process

Before starting the analysis, the dataset required several cleaning and preparation steps.

The following changes were applied:

- Removed rides with negative duration
- Removed extreme outliers using the 99th percentile (88 minutes)
- Removed records with missing end station information
- Created new variables:
  - ride length (minutes)
  - month
  - day of week
  - hour
