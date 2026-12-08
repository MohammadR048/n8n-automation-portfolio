# Webhook Data Transformation & Validation

## Project Overview

This project is a configurable n8n workflow that receives customer data through a webhook, transforms it into a standardized structure, and validates required fields.

It supports different data formats through configurable field mappings, without requiring changes to the main transformation logic.

## Workflow Preview

![Webhook Data Transformation & Validation](workflow-screenshot.png)

## Key Features

- Supports single records and multiple records.
- Configurable field mapping.
- Automatic data type conversion (String, Number, Boolean, Date).
- Removes unnecessary whitespace.
- Converts empty strings to null values.
- Supports default values for fields.
- Validates required fields and reports errors.
- Returns transformed data as a JSON response.

## How It Works

1. **Receive Data:** Accepts incoming data through an HTTP POST webhook.
2. **Configure Field Mapping:** Defines how incoming fields should be renamed and processed.
3. **Transform Records:** Converts data types, applies formatting rules, and validates required fields.
4. **Return Results:** Sends the transformed data and validation report back as a JSON response.

## Technologies Used

- n8n
- JavaScript
- Webhooks
- JSON

## Project Purpose

The goal of this project is to make data transformation and validation reusable and configurable, helping prepare incoming data for integration with other systems.

**Author:** Mohammad Rezaei
