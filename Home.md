# Option Pricing Algorithm Deployment - Wiki

Welcome to the wiki page for the Option Pricing Algorithm Deployment project. This page provides detailed information about the project, its components, and how to use and contribute to it.

## Overview

The Option Pricing Algorithm Deployment project aims to leverage the power and scalability of AWS cloud services to launch an option pricing algorithm. It utilizes a Flask application that incorporates the Black Scholes Option Pricing model. The project provides a user-friendly web interface for users to input their data and obtain option pricing results.

## Components

The project consists of the following key components:

1. **Flask Application**: The Flask application serves as the main backend component of the project. It receives user input, processes it, and triggers the option pricing algorithm. It also generates the output data and displays it through a web interface.

2. **Black Scholes Option Pricing Model**: The Black Scholes model is used to calculate option prices based on various input parameters such as stock price, strike price, time to expiration, risk-free interest rate, and volatility. The model is integrated into the Flask application for accurate and efficient pricing calculations.

3. **AWS Services**:
   - **AWS Lambda**: A serverless computing service that runs the option pricing algorithm. It is triggered by file uploads to an S3 bucket and performs the necessary calculations on the input data.
   - **S3 Bucket**: An object storage service used to store input and output JSON files. The S3 bucket triggers the AWS Lambda function upon file upload and stores the results.
   - **EC2 Instances**: Virtual servers that host the Flask application and process the output JSON data. They generate new HTML templates to display the calculated option pricing results.
   - **Auto Scaling**: Service that automatically adjusts the number of EC2 instances based on the workload and demand to ensure scalability.
   - **Load Balancer**: Distributes incoming traffic across multiple EC2 instances for high availability and improved performance.

## Usage

To use the Option Pricing Algorithm Deployment project, follow these steps:

1. **Access the Web Interface**: Open a web browser and enter the URL or IP address of the deployed Flask application running on the EC2 instance.

<img width="506" alt="image" src="https://github.com/JohnsL-U/Option-Pricing-Algorithm-Deployment/assets/93824716/1c1cfafa-f240-491a-b3d8-845336585461">


2. **Enter Input Data**: Use the user-friendly web interface to enter the required input parameters for the option pricing calculation. These parameters typically include stock price, strike price, time to expiration, risk-free interest rate, and volatility.

3. **Perform Calculation**: Submit the entered input data to trigger the option pricing algorithm. The Flask application processes the input data, converts it into JSON format, and uploads it to an S3 bucket.

4. **View Results**: The uploaded input file triggers the AWS Lambda function, which retrieves the input data, performs the option pricing calculation using the Black Scholes model, and generates the output JSON file. The output file is stored in another S3 bucket.

5. **Display Calculated Results**: The EC2 instance retrieves the output JSON file from the S3 bucket, processes the data, and generates a new HTML template. The new template is displayed to the user, showing the calculated option pricing results.

<img width="468" alt="image" src="https://github.com/JohnsL-U/Option-Pricing-Algorithm-Deployment/assets/93824716/97edda99-ee62-4309-b5cf-71942332a35d">

## Architecture

<img width="479" alt="image" src="https://github.com/JohnsL-U/Option-Pricing-Algorithm-Deployment/assets/93824716/d729ea2b-c8b3-41ee-b25b-fb89fa28b63c">




