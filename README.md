# StormdrainSage
> Municipal stormwater billing and EPA MS4 compliance for public works teams still running on decade-old spreadsheets

StormdrainSage is an early-stage prototype for municipal stormwater utilities that need to calculate impervious surface fees, manage ratepayer billing, and produce EPA MS4 permit reports. It's aimed at small-to-mid-size cities and counties whose stormwater programs have outgrown Access databases and manual spreadsheet workflows.

## Features
- Impervious surface fee calculation based on parcel data pulled from county GIS
- MS4 annual report generation to support EPA permit compliance
- Ratepayer billing management and invoice generation
- Online ratepayer portal for fee appeals and account review
- Admin dashboard for public works staff to review parcels and billing runs

## Integrations
- County GIS / parcel data sources (shapefile and WFS ingestion scaffolded)

## Architecture
The project is structured as a single web application with a server-side backend handling fee calculation logic and report generation, and a frontend serving both the staff admin interface and the public-facing ratepayer portal. Data models cover parcels, accounts, billing periods, and permit reporting cycles. No production database or deployment infrastructure is configured yet.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT