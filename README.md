# Automated Ticket Routing System

## Overview
The Automated Ticket Routing System is a ServiceNow-based project designed to streamline IT support operations by automatically assigning support tickets to the appropriate support group based on the selected issue type. The system reduces manual effort, improves routing accuracy, and enhances overall ticket management.

## Problem Statement
In many organizations, support tickets are assigned manually, which can lead to:
- Delayed ticket resolution
- Incorrect ticket assignments
- Increased workload for support teams
- Reduced operational efficiency

## Solution
This project automates the ticket assignment process using ServiceNow Flow Designer. When a ticket is created, the system evaluates the issue type and routes it to the appropriate support group without manual intervention.

## Features
- Automatic ticket assignment
- Rule-based routing using Flow Designer
- Role-based access control using ACLs
- Custom table for ticket management
- Custom forms with issue type selection
- User, Group, and Role Management

## Technologies Used
- ServiceNow
- Flow Designer
- Access Control Lists (ACLs)
- Custom Tables
- Form Designer
- User & Role Management

## Workflow
1. User creates a support ticket.
2. User selects the issue type.
3. Flow Designer triggers automatically.
4. Based on predefined conditions, the ticket is assigned to the correct support group.
5. Authorized users process the ticket according to their roles.

## Example Routing
| Issue Type | Assigned Group |
|------------|----------------|
| Certificate Issue | Certificate Support Group |
| 404 Error | Platform Support Group |
| Login Issue | Authentication Support Group |

## Security
- Table-level ACLs control access to ticket records.
- Field-level ACLs protect sensitive fields.
- Role-based access ensures only authorized users can view or modify tickets.

## Benefits
- Reduced manual effort
- Faster ticket assignment
- Improved routing accuracy
- Better security through role-based access
- Scalable and maintainable solution

## Future Enhancements
- SLA-based escalation
- Email notifications
- AI-based ticket routing
- Dashboards and reporting
- Integration with Predictive Intelligence
