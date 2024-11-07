# Frameworks, Libraries, and Tools Used:

### Playwright
For screenshots and navigating websites. [https://playwright.dev/](https://playwright.dev/)

### OpenAI API 
For parsing data and converting it to JSON formatting. [https://openai.com/](https://openai.com/)

### Tesseract.js 
For reading website screenshots using Optical Character Recognition. [https://tesseract.projectnaptha.com/](https://tesseract.projectnaptha.com/)

### MongoDB (Atlas)
Our MongoDB database is hosted on the cloud and we are inserting JSON golf data into the database and we will eventually be querying that data for our API. [https://www.mongodb.com/products/platform/atlas-database](https://www.mongodb.com/products/platform/atlas-database)

### React
Our main front end language that we are using to construct our User Interface. [https://react.dev/](https://react.dev/)

### Vite
Local development JavaScript server that we are using for development and testing. [https://vite.dev/](https://vite.dev/)

### Feathers
We will be using feathers to integrate our MongoDB database on our React front-end so that we can easily connect to it. [https://feathersjs.com/api/databases/mongodb](https://feathersjs.com/api/databases/mongodb)

### Bootstrap
We will integrate bootstrap CSS library to enhance our UI and its functionality. [https://getbootstrap.com/](https://getbootstrap.com/)

---

## Package Manager:

### NPM
Default package manager for Node.js. Allows for easy install, sharing, and management of JavaScript packages and dependencies. [https://www.npmjs.com/](https://www.npmjs.com/)

---

## Team Contributions/Responsibilities:

### Phillip
I will be mainly responsible for web crawling, scraping data from store sites and parsing data before it gets stored.

### Tanner
I will be responsible mostly for the front-end development (style, format, routing, client setup).

### Sam
I will be mainly responsible for the back-end database work and ensuring that the database is queried properly to filter golf results when returned to the user.

---

## Deployment Plan:

We are thinking about a few options but heavily considering hosting the site on google cloud run. We are also thinking about possibly using Google Cloud Computer Engine for running the server-side web scraping.

---

## URL Documentation:
We do not have a set URL yet, however we currently have the `/search`, `/sell`, `/about`, and `/more` suffixes.

---

## REST API Documentation:
We plan on integrating the Feathers API into our project in order to make the process of accessing our mongoDB database easier.

---

## Database Schema:
Right now, we have 1 cluster in our mongoDB database that we named GolfData. Each entry in our cluster is a specific golf item that includes the price of the item, the website the deal was found on, a brand name, and a product title.  
