# Sales Summary Dashboard

A simple, single-page web application designed to fetch, process, and display total sales data from a `data.csv` file.

## Features

-   **Data Fetching:** Automatically retrieves sales data from `data.csv` located in the same directory.
-   **CSV Parsing:** Parses the CSV content to extract relevant sales figures.
-   **Sales Calculation:** Sums the 'sales' column to provide a grand total.
-   **Dynamic Display:** Shows the total sales prominently on the page.
-   **Dynamic Title:** Updates the browser tab title with the total sales sum.
-   **Responsive Design:** Built with Tailwind CSS for a modern and responsive user interface.

## Setup

To run this application, follow these simple steps:

1.  Ensure you have `index.html` and `data.csv` in the same folder.
2.  Open `index.html` in your preferred web browser.

That's it! The application will automatically load the data, calculate the sum, and display it.

## Project Structure

-   `index.html`: The main and only HTML file containing all the application's structure, styling (Tailwind CSS via CDN), and JavaScript logic.
-   `data.csv`: The comma-separated values file containing the sales data. It is expected to have a column named `sales`.

## Technologies Used

-   **HTML5:** For the page structure.
-   **Tailwind CSS:** For styling and responsive design (via CDN).
-   **JavaScript:** For data fetching, CSV parsing, and dynamic content updates.