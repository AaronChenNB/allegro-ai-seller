# AI Seller Management gpt

Version: 1.0.0

## Application Overview

AI Seller Management gpt is an internal application under development, designed to support the management and business analysis of our own Allegro seller account.

## Intended Features

- Sales and order analysis
- Product performance analysis
- Inventory monitoring
- Billing and platform fee analysis
- Payment history analysis
- Shipment and logistics analysis
- Product profitability calculations
- AI-assisted business reporting

## Allegro API Integration

The application is designed to use the official Allegro REST API with OAuth 2.0 Device Authorization Flow.

Requested API permissions:

- allegro:api:sale:offers:read
- allegro:api:sale:settings:read
- allegro:api:orders:read
- allegro:api:billing:read
- allegro:api:payments:read
- allegro:api:shipments:read

## Application Purpose

This application is intended exclusively for internal business operations and analysis of our authorized Allegro seller account. It is not intended for commercial distribution to third-party sellers.

## Data Security and Privacy

The initial integration is designed to operate with read-only permissions. API credentials, access tokens and confidential business information must be stored securely outside this public repository.

Customer data must be processed only when necessary and in accordance with applicable data protection requirements.

The application will not automatically modify offers, prices, orders or payments.

## Development Status

Currently under development. The Allegro API integration and AI reporting functionality have not yet been deployed.

This is an independent internal project and is not an official Allegro or OpenAI application.
