# Google-Data-Analytics-Capstone-Cyclistic
Análisis estratégico de conversión de usuarios usando SQL y marcos de negocio

## Introduction

Cyclistic is a bike-sharing program operating in the city of Chicago. The system provides a network of bicycles distributed across hundreds of stations throughout the city, allowing users to unlock a bike at one station and return it at another location within the service area.

The service offers multiple pricing options, including single rides, day passes, and annual memberships. As a result, Cyclistic users fall into two main categories: casual riders, who pay per trip or purchase day passes, and members, who subscribe through an annual membership.

Annual members generate more stable and predictable revenue for the company. For this reason, Cyclistic's marketing team aims to increase the number of annual memberships by converting casual riders into members.

Understanding how these two user groups interact with the bike-sharing system is essential for identifying opportunities to support this objective.

---

## Business Objective

Cyclistic's marketing team has been tasked with designing strategies to convert casual riders into annual members.

To support this objective, the analysis focuses on answering three key questions:

1. How do casual riders and annual members differ in their use of Cyclistic bikes?

2. Why might casual riders consider purchasing an annual membership?

3. How could marketing strategies encourage casual riders to become annual members?

To address these questions, this project analyzes historical trip data from the Cyclistic bike-sharing system.

---

## Key Analytical Questions

To better understand user behavior and identify potential conversion opportunities, the analysis explores the following questions:

* How does bike usage vary across months of the year?

* How does usage differ between weekdays and weekends?

* At what times of day is the service most frequently used?

* What is the average ride duration for casual riders compared to members?

* Which stations are used most frequently within the system?

* Are there behavioral patterns among casual riders that resemble those of annual members?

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
