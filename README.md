# Azimuth Deck

**An operational workspace for maps, alerts and AI-assisted signal analysis.**

![Synthetic weather data and schematic map · no live operations](assets/workflow-mockup.svg)

*Illustrative mockup with fictional data. It shows the workflow, not a screenshot of the product.*

[Visit Azimuth Deck](https://www.azimuthdeck.com/)

## Product screenshot

[![Azimuth Deck’s public intelligence map interface](https://www.azimuthdeck.com/images/map-hero.webp)](https://www.azimuthdeck.com/)

*Screenshot from the public Azimuth Deck website. The worked example below uses a fictional weather notice.*

## The problem

When information is scattered across maps, dashboards and alerts, it takes work to tell which signals matter and how recently they were updated.

## The product

Azimuth Deck brings geospatial signals into a common map, lets users set rule-based alerts and offers AI-assisted summaries alongside the underlying information. The interface makes clear that refresh schedules vary by source.

## Example: from a map signal to a useful alert

*Illustrative scenario using synthetic data.*

1. A logistics team monitors a fictional region for severe-weather notices that could disrupt a planned delivery route.
2. An incoming notice appears on the map with its source and update time. A rule flags notices relevant to the region.
3. The team reviews the summary and the underlying notice before deciding whether the route needs changing.

## Design decision

Separate a rule match from an AI interpretation. The rule tells the operator why an alert appeared; the summary helps them read it faster. Neither replaces the source or the operator's judgement.

## About this repository

This is a standalone public showcase. It does not include production source, infrastructure, non-public feeds or operational records. The production repository remains private.
