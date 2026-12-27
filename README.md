# My Cloud App — PaaS Web Deployment

A minimal Flask web application built and deployed to illustrate the Platform-as-a-Service (PaaS) model—shipping a live web app without manually setting up or maintaining servers.

## Live Demo
[Open the deployed app](https://cloud-activity-1-nmk8.onrender.com/)

## Overview
The application accepts a user's name through a simple web form, processes the input on the server, and displays a personalized greeting.

## Stack

| Tool | Role |
| :--- | :--- |
| Python & Flask | Server-side logic and routing |
| HTML & CSS | Page layout and styling |
| Gunicorn | Production WSGI server |
| GitHub | Code hosting and version control |
| Render | Managed PaaS hosting |

## Preview
[assets/preview.png](assets/preview.png)

## Deployment Details
This repository is connected directly to Render for automatic deployment on every push.

- **Build Command:** `pip install -r requirements.txt`
- **Start Command:** `gunicorn app:app`

All runtime provisioning, scaling, and server maintenance are handled by Render.
