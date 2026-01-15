# Automation-web-scrapping-project
This robust ELT pipeline scrapes Pixxel job listings from Darwinbox career API (23 pages), extracts structured job data including dynamic descriptions, and outputs database-ready in postgresql for Kotak Securities integration.
Core Functionality
Extracts 230+ jobs with title, experience range, location, posted date, and full HTML job descriptions via XPath. Hardcoded fields support legacy "existing client" workflows. Handles JSON-in-HTML parsing edge cases reliably stores structured data in SQLite database, and enables SQL UPDATE/DELETE/INSERT for Kotak Securities job database integration
