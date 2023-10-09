
# Tech Group Finder App Documentation

## Introduction

Welcome to the documentation page for the Tech Group Finder app. This wiki provides an overview of the application, its components, and how to set it up.

## Table of Contents

- [Introduction](#introduction)
- [Project Overview](#project-overview)
- [Repository Structure](#repository-structure)
- [Running the App](#running-the-app)
- [Configuration](#configuration)
- [Deployment](#deployment)


[[https://github.com/MankradoN/TechGroupFinder/blob/master/image_wiki/label_usage.png|alt=app_screenshot]]

## Project Overview

The Tech Group Finder app is designed to help users discover tech groups in their area based on location, interests, or diversity groups. It utilises Elasticsearch for efficient search capabilities, a React TypeScript frontend,a mysql database backend.

The data sample has the following attributes:
[[https://github.com/MankradoN/TechGroupFinder/blob/master/image_wiki/data_sample.png|alt=data_sample]]

CustomResultsView file processes the fields and utilises the organization_logo, name, city and url to render the app.

## Repository Structure

The project repository will organised as follows:

- `app/`: Contains the React TypeScript frontend code.
- `docker-compose.yml`: Defines the Docker Compose configuration.
- `nginx/`: Contains Nginx configuration files for authentication and reverse proxy.
- `setup/`: Includes scripts and files for configuring the host system.
- `.github/`: Houses GitHub Actions workflows for continuous integration and deployment.

The web application will have an Nginx front end acting as an authenticator proxy, user account management, and data storage in a MySQL database. When users log into their accounts, they will be able to access saved groups.

## Running the App

To run the Tech Group Finder app locally, follow these steps:

1. Clone the repository to your local machine.
2. Install Docker and Docker Compose if not already installed.
3. Adjust your host configuration as described in the `setup/` directory.
4. Run `docker-compose up -d` to start the application.

For detailed setup instructions, please refer to the [Setup Guide](../../wiki/Setup-Guide).


## Monitoring
[[https://github.com/MankradoN/TechGroupFinder/blob/master/image_wiki/query_analytics.png| alt=top_queries]]
[[https://github.com/MankradoN/TechGroupFinder/blob/master/image_wiki/dashboard.png| alt=monitoring_dashboard]]

As an administrator, I have the capability to access the top queries displayed on the timeseries graph. Additionally, I can enable the dashboard to monitor the API operations' status codes, timestamps, methods, and API endpoints. This functionality is invaluable for assessing the overall performance of the application and identifying which searches are receiving the most attention. It serves as a key indicator for data trends and provides insights that help me set up alarms effectively

## Configuration

- The app can be configured using environment variables. Check the `.env` file for configuration options.
- Elasticsearch configuration is specified in the Elasticsearch service section of the `docker-compose.yml` file.
- Nginx configuration can be found in the `nginx/` directory.

## Deployment

Deploying the Tech Group Finder app to a production environment involves configuring your server and setting up a production-ready Elasticsearch cluster. For detailed deployment instructions, please refer to the [Deployment Guide](../../wiki/Deployment-Guide).




































Welcome to the TechGroupFinder wiki!
