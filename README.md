# Electrohub
Premium multi-page electronics eCommerce frontend built with HTML, CSS, and JavaScript. Features category filtering, dynamic product rendering, cart system using localStorage, responsive UI, and modern marketplace design.
# ElectroVibe

Premium electronics eCommerce frontend built using pure HTML, CSS, and JavaScript.

## Features

- Multi-page architecture
- 40 dynamic electronics products
- Category filtering
- Product detail page
- Shopping cart with localStorage
- Responsive layout
- Modern UI with icons
- Clean folder structure

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Font Awesome Icons

## How to Run

1. Clone the repository
2. Open folder in VS Code
3. Run with Live Server

## Project Structure

ecom/
 ├─ index.html
 ├─ smartphones.html
 ├─ laptops.html
 ├─ headphones.html
 ├─ product.html
 ├─ cart.html
 ├─ styles.css
 └─ script.js
# ElectroHub

## Deployment Architecture

This project is deployed on AWS using the following infrastructure:

- 3 x EC2 (Ubuntu 22.04, t2.micro)
- Nginx Web Server
- Classic Load Balancer
- Region: ap-south-1 (Mumbai)

## Deployment Flow

Client
→ AWS Classic Load Balancer
→ EC2 Instances (Nginx)
→ Static Website Files

## Server Setup

1. Launch EC2 Instances
2. Install Nginx
3. Clone GitHub Repository
4. Copy files to /var/www/html
5. Restart Nginx
6. Register EC2 instances to Load Balancer

## Access

Application is accessible via Load Balancer DNS:

http://<load-balancer-dns>

## Technology Stack

- HTML
- CSS
- JavaScript
- Nginx
- AWS EC2
- AWS Classic Load Balancer
