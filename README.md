# Product Catalog App

This project is a simple web application that displays a list of products in a table. It is built with Express and EJS, and the data is stored in a JavaScript array.

## Problem Statement

Create a product catalog page that:

- loads product information from a data source,
- renders all products in a clean table,
- shows each product's name, description, price, image, and rating,
- serves the page through a Node.js/Express app.

The project already contains sample product data, images, and a basic MVC-style structure. The goal is to use that structure to display the products on the homepage.

## What the app does

When you open the app in a browser, it shows a page like this:

- a table of products,
- product ID,
- product title,
- description,
- price,
- image,
- rating value,
- rating count.

The app uses:

- Express for the server and routing,
- EJS for rendering the HTML view,
- a model/controller pattern to separate logic from the UI.

## Project Structure

```text
.
├── index.js
├── server.js
├── package.json
├── src/
│   ├── assets/
│   │   ├── products.js
│   │   └── images/
│   ├── controllers/
│   │   └── product.controller.js
│   ├── models/
│   │   └── product.model.js
│   └── views/
│       └── product.ejs
└── README.md
```

## Important Files

- `src/assets/products.js` — contains the product data used by the app.
- `src/models/product.model.js` — exposes the product list to the controller.
- `src/controllers/product.controller.js` — fetches products and passes them to the view.
- `src/views/product.ejs` — renders the product table in the browser.
- `index.js` — sets up Express and the homepage route.
- `server.js` — starts the server on port 3000.

## How it works

1. The server starts in `server.js`.
2. `index.js` creates the Express app.
3. The homepage route calls the controller.
4. The controller asks the model for product data.
5. The model returns the array from `products.js`.
6. The EJS template renders that data into an HTML table.

## Run the project locally

1. Open a terminal in the project folder.
2. Install dependencies:

```bash
npm install
```

3. Start the application:

```bash
npm start
```

If `nodemon` is not installed in your environment yet, you can run the app directly instead:

```bash
node server.js
```

4. Open this URL in your browser:

```text
http://localhost:3000/
```

## Expected Result

The homepage should display a product catalog table with product details and images loaded from the local asset folder.

## Notes

- This is a frontend demo project, not a database-backed application.
- The products are static and stored in JavaScript.
- The images are already included under `src/assets/images/`.

## Tech Stack

- Node.js
- Express
- EJS
- JavaScript (ES modules)
