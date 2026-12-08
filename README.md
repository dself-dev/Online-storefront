# InventoryHub – Tools & More

## Project Overview

InventoryHub is a full-stack online storefront and inventory management application designed to solve a real-world inventory and sales management problem.

After purchasing several pallets of tools, equipment, and miscellaneous merchandise with a few other individuals, our inventory became distributed across multiple locations.

Rather than relying exclusively on Facebook Marketplace, Craigslist, and eBay, this application provides a centralized storefront where customers can browse available merchandise. Individual product links can also be shared with potential customers through existing marketplaces.

The application is designed to simplify inventory management, product listings, image uploads, pricing updates, and customer inquiries without requiring manual changes to the website's HTML.

## Technology Stack

### Frontend
- HTML5
- CSS3
- JavaScript
- Fetch API
- JSON

### Backend
- Python 3.12
- FastAPI
- Uvicorn
- Pydantic
- REST API
- Python-dotenv

### Database
- MySQL
- MySQL Connector for Python
- Relational database design
- SQL and CRUD operations

### Development Tools
- Visual Studio Code
- Git and GitHub
- MySQL Workbench
- Swagger UI

## Planned Features

- Responsive online storefront
- Dynamic product listings
- Multiple photographs per product
- Individual product URLs
- Inventory tracking across multiple locations
- Customer email inquiries
- Secure administrative dashboard
- Product image uploads
- Product creation, editing, and deletion
- Product availability and pricing management

## Application Architecture

The frontend communicates with the FastAPI backend through HTTP requests and JSON responses. The backend communicates with a MySQL relational database to retrieve and manage inventory records.

Database credentials are stored separately using environment variables and excluded from version control.

## Project Status

Currently under active development.

This application also serves as a software engineering portfolio project demonstrating practical full-stack development, REST API design, relational database management, security, and deployment.