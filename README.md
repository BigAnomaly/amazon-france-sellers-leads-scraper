[Amazon France Sellers Leads Scraper](https://apify.com/xmiso_scrapers/amazon-france-sellers-leads-scraper?fpr=data)

# Amazon France Sellers Scraper

## Overview

The **Amazon France Sellers Scraper** is a powerful and user-friendly tool designed to extract detailed seller information from Amazon.fr. This actor allows you to gather valuable business leads by scraping seller details based on your chosen product type and category.

Looking for GERMAN Amazon Seller Leads? [Click here](https://apify.com/xmiso_scrapers/amazon-de-sellers-leads-scraper)

---

## Features

- Scrapes essential seller information such as:

- Seller ID
- Business Name
- Business Type
- Registration Number
- VAT Number
- Contact Details (Phone, Email, Address)
- Associated ASINs
- Product Name and Category
- Supports sorting by different methods, including relevance, price, and customer reviews.
- Configurable results limit (up to 100 sellers per run).

---

## Input Schema

### Required Inputs

1. **`keyword`** *(string)*

- **Description:** The product type or name you are looking for.
- **Example:** `"shirt"`
2. **`amazon_category`** *(string)*

- **Description:** The Amazon category to target.
- **Example:** `"fashion-womens"`
- **Options:** A wide range of categories, such as:

- Alexa Skills
- Amazon Devices
- Clothing, Shoes & Jewelry
- Grocery & Gourmet Food
- Sports & Outdoors

*(For a full list, see the input schema in the actor configuration.)*

---

### Optional Inputs

1. **`sort_by`** *(string)*

- **Description:** Select how to sort the results.
- **Options:**

- Featured (default)
- Best Sellers
- Price: Low to High
- Price: High to Low
- Avg. Customer Review
- Newest Arrivals
2. **`max_results`** *(integer)*

- **Description:** Maximum number of sellers to scrape.
- **Default:** 20
- **Maximum:** 100

---

## Output Schema

The scraper outputs a dataset with the following fields:

- **Seller ID**: Unique identifier for the seller.
- **Seller Page URL**: Direct link to the seller's page on Amazon.fr.
- **Business Name**: The name of the seller's business.
- **Business Type**: The type of business entity.
- **Registration Number**: Business registration number (if available).
- **VAT Number**: VAT identification number.
- **Phone Number**: Contact phone number (if available).
- **Email**: Contact email address (if available).
- **Business Address**: Full business address.
- **Country Code**: Seller's country of operation.
- **ASIN**: Associated product ASIN.
- **Product Name**: Name of the product linked to the seller.
- **Category**: Category of the product.

---

## Usage Example

### Input Example:

```
{
  "keyword": "laptop",
  "amazon_category": "computers",
  "sort_by": "price-asc-rank",
  "max_results": 50
}
```