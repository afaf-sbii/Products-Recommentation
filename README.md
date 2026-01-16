# Java Product Recommendation Project

## Overview
This project is a comprehensive Java application designed to scrape, process, and recommend products. It includes modules for data collection, preprocessing, machine learning-based recommendation, and a user interface.

## Project Structure

The project is organized into the following modules:

- **01_scrapping/**: Contains source code for scraping product data from the web.
- **02_data_collection/**: specific data collection logic or raw data storage.
- **03_preprocessing/**: Scripts and classes for cleaning and transforming raw data.
- **04_recommendation_model/**: The core logic for the recommendation algorithm (TF-IDF, Cosine Similarity, etc.).
- **05_user_interface/**: The Swing-based graphical user interface for interacting with the system.
- **06_tests/**: Unit tests to ensure system reliability.
- **docs/**: Project documentation.
- **diag/**: Diagrams associated with the project.

## Getting Started

### Prerequisites
- Java Development Kit (JDK) installed and configured.

### Running the Application
The project includes batch scripts for easy execution:

1.  **Compile the project:**
    ```bash
    compile.bat
    ```

2.  **Run the application:**
    ```bash
    run.bat
    ```

3.  **Run Unit Tests:**
    ```bash
    test_junit.bat
    ```

## Features
- **Web Scraping:** Automated extraction of product details.
- **Data Preprocessing:** Tokenization, stop-word removal, and vectorization.
- **Recommendation Engine:** Suggests products based on similarity metrics.
- **Interactive UI:** User-friendly interface to browse and view recommendations.
