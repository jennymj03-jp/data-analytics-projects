# Power BI & Microsoft Fabric – Automated Refresh Monitoring and Email Alert System

## Project Overview
This project focuses on automating Power BI semantic model refresh monitoring using Microsoft Fabric, Python, SQL and Power BI REST API.

The solution monitors refresh history, identifies failed and disabled refresh events, classifies known errors and triggers email notifications.

## Business Problem
Manually monitoring multiple Power BI semantic models and investigating refresh failures can be time-consuming.

This solution centralises monitoring and helps teams identify refresh issues through automated notifications.

## Technologies Used
- Python
- Advanced SQL
- Microsoft Fabric
- Power BI REST API
- Fabric Warehouse
- Fabric Data Pipelines
- Office 365 Email

## Key Features
- Automated Power BI refresh monitoring
- REST API integration
- Refresh failure detection
- Rule-based error classification
- SQL-based data storage
- Duplicate event prevention
- Automated email notifications
- Pipeline failure notifications

## Architecture
Power BI Semantic Models → Python Monitoring Notebook → Power BI REST API → Fabric Warehouse → Fabric Pipeline → Office 365 Email Alerts

## Error Categories
- Overlapping refresh
- Missing columns
- Invalid credentials
- API / Web source failures
- Navigation key errors
- Unknown errors

## Business Benefits
- Reduces manual monitoring
- Improves visibility into refresh failures
- Standardises error categorisation
- Supports faster troubleshooting
- Improves reporting reliability

## Skills Demonstrated
SQL | Python | Power BI | Microsoft Fabric | REST API | Data Pipelines | Data Quality | Automation | Analytical Thinking
