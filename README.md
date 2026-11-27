# Enterprise Cloud Service Catalog

## Project Description

The Enterprise Cloud Service Catalog is a Node.js web application developed using the Express framework. It provides a simple interface to explore cloud services and monitor application health through REST API endpoints.

## Technologies Used

- Node.js
- Express.js
- HTML
- CSS
- JavaScript

## Features

1. Displays an Enterprise Cloud Service Catalog homepage.
2. Provides a cloud services API.
3. Provides a system status API.
4. Supports local and cloud deployment environments.

## Project Folder Structure

```text
cloud-catalog/
│
├── public/
│   └── index.html
│
├── .gitignore
├── README.md
├── package.json
├── package-lock.json
├── server.js
└── vercel.json
```

## Port Configuration: Local vs Vercel (100 Words)

During local development, the application runs on port 8080 using the configuration `process.env.PORT || 8080`. This allows developers to test the website at `http://localhost:8080`. The port is selected from the environment when one is provided; otherwise, the application uses 8080. When deployed on Vercel, the platform manages the production environment and assigns the appropriate port configuration. The application reads this value through `process.env.PORT` rather than forcing port 8080. This makes the same Express application suitable for both local development and cloud deployment. Therefore, port 8080 is used as the local default, while Vercel controls production routing and execution of incoming requests.

## API Endpoints

- `GET /api/services` – Returns available cloud services in JSON format.
- `GET /api/status` – Returns application health information.

## Developer Details

**Name:** Priya Jain

**Roll Number:** 2648047

**GitHub Repository:** https://github.com/PriyaJain19/cloud-catalog

**Live Website:** https://cloud-catalog-khaki.vercel.app/