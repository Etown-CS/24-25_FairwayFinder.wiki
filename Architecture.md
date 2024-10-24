# Project Overview

This project aims to scrape and parse golf product data from various store websites, then store and query this data using a MongoDB database. We will present this data on a React front-end with an integrated API.

## Frameworks, Libraries, and Tools Used

### Playwright
- **Purpose**: For screenshots and navigating websites.
- **Usage**: We use Playwright to automate website navigation and take screenshots of the web pages for data extraction.

### OpenAI API
- **Purpose**: Parsing data and converting it to JSON format.
- **Usage**: OpenAI API is used to process the extracted data and generate structured JSON that can be stored in the database.

### Tesseract.js
- **Purpose**: Optical Character Recognition (OCR).
- **Usage**: Tesseract.js reads text from the website screenshots to extract relevant information from the images.

### MongoDB (Atlas)
- **Purpose**: Cloud-based database solution.
- **Usage**: We use MongoDB Atlas to store and manage the JSON golf data. The data will later be queried via the API to return results based on user requests.

### React
- **Purpose**: Front-end development.
- **Usage**: We use React to build the user interface for presenting golf product data and interacting with the database.

### Vite
- **Purpose**: Local development server.
- **Usage**: Vite is used for efficient local development and testing of the React front-end.

### Feathers
- **Purpose**: Back-end integration.
- **Usage**: Feathers will connect the React front-end with MongoDB, making it easy to query the database and interact with the stored data.

### Bootstrap
- **Purpose**: Front-end styling and UI functionality.
- **Usage**: We integrate the Bootstrap CSS library to enhance the UI and provide responsive and user-friendly components.

---

## Package Manager

### NPM
- **Purpose**: Node.js package manager.
- **Usage**: NPM is used to install, share, and manage JavaScript packages and dependencies throughout the project.

---

## Team Contributions and Responsibilities

### Phillip
- **Role**: Web Crawler / Data Parsing
- **Responsibilities**: Responsible for web crawling, scraping data from store websites, and parsing the data before it gets stored in the database.

### Tanner
- **Role**: Front-End Developer
- **Responsibilities**: Primarily focused on front-end development, including styling, formatting, routing, and client setup.

### Sam
- **Role**: Back-End Developer / Database Manager
- **Responsibilities**: Responsible for the back-end, ensuring that the MongoDB database is queried correctly and returns relevant golf results to the user.
