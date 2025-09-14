# Project3

# Summary of Uber Rides Dataset Analysis
# Overview

Dataset contains 678 records with 45 columns, capturing detailed trip-level data about Uber rides, drivers, vehicles, pricing, and associated weather conditions.

# Key Findings
# Trip Characteristics

Most trips are marked as Completed (668 out of 678).

Predominantly recorded from Uber (642 trips), with a few from other apps.

Majority of rides are uberX type (611 trips), with some variation in other ride categories.

Trips cover distances from 0.01 km to ~47 km, with an average of ~10 km.

# Pricing & Surge

Prices are reported in RUB and USD, with exchange rate averaging 60.5 RUB/USD.

Average trip price: ~$5.06 (USD).

Surge multiplier: mostly 1.0 (no surge), with rare peaks up to 2.9.

# Drivers & Vehicles

628 unique drivers recorded.

Top vehicle make: Hyundai (118 cars), with Hyundai Solaris (104 trips) most common model.

Driver gender: Majority are Male (659 drivers).

# Geography

Trips are concentrated in Saint Petersburg, Russia (640 trips).

All rides in dataset are within Russia.

Pickup and drop-off coordinates indicate short- to medium-range city trips.

# Timing & Waits

Trips include trip_time, wait_time, and total_time; most rides have short wait times and average trip times under 30 minutes.

Example of typical total ride time: ~25 minutes.

# Weather Conditions

Temperature during trips ranges from -22°C to +32°C.

Average temperature: ~5°C, reflecting cold-weather conditions.

Weather: Mostly cloudy or partly cloudy (540+ rides).

Humidity: Avg ~78%.

Wind speed: Avg ~3.5 m/s.

Precipitation: Mostly none (564 rides).

Data Completeness and Quality

Most fields are well-populated, but surge_multiplier (35 missing values) shows some gaps.

Price fields are consistent, but some stored as text (RUB) instead of numeric.

Trip metadata (images, phone numbers, license plates) anonymized.

Weather and location data are consistently available.

# Conclusion

The dataset provides a detailed view of urban ride-hailing patterns in Saint Petersburg, Russia. It highlights:

Dominance of Uber and uberX rides.

A mostly stable pricing system, with surge pricing being rare.

Typical city trip profile: ~10 km, ~25 minutes, ~$5.

Weather strongly skewed toward cold and cloudy conditions.

Future work could include:

Analyzing surge pricing patterns against time and weather.

Driver-level performance analysis.

Clustering trips by distance, price, and location to reveal demand hotspots.
