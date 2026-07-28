# Simplified Route Optimization Web Application

A Flask-based web application that automates route planning using the OpenRouteService Geocoding and Optimization APIs.

The application allows users to upload a list of client locations, define a starting location, and generate an optimized travel route that minimizes driving time and improves field efficiency.

---

## Key Features

- CSV-based workflow for client locations
- Address cleaning and validation
- Geocoding with OpenRouteService
- Multi-stop route optimization
- Return-to-origin routing
- CSV export of optimized routes
- Web-based user interface built with Flask

---

## Technology Stack

- Python
- Flask
- Pandas
- Requests
- OpenRouteService API

---

## Workflow

1. Upload a CSV containing client addresses.
2. Validate and clean address data.
3. Geocode locations using OpenRouteService.
4. Generate an optimized route sequence.
5. Return the route to the original starting location.
6. Export results as a CSV file.

---

## Input Requirements

Required columns:

```text
Address
Client
```

Example:

```csv
Address,Client
123 Main Street Raleigh NC,ABC Company
456 Oak Road Cary NC,XYZ Industries
```

---

## Installation

```bash
git clone https://github.com/yourusername/route-optimization-app.git

cd route-optimization-app

pip install flask pandas requests
```

Configure your OpenRouteService API key:

```bash
export ORS_API_KEY=YOUR_API_KEY
```

Run the application:

```bash
python app.py
```

---

## Skills Demonstrated

- Python application development
- REST API integration
- Data cleaning and validation
- Geospatial analysis workflows
- Route optimization concepts
- Flask web development

---

## Future Enhancements

- Interactive route mapping
- Travel time reporting
- Multi-vehicle optimization
- GIS dashboard integration
