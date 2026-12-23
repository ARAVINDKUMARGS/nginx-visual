# Nginx on EC2 — Visual Guide

By Aravind Kumar GS. Hands-on: launched EC2 in custom VPC public subnet, installed Nginx, served custom page, verified with curl and browser, terminated and cleaned up. Steps Launch EC2 → Security Group → Connect → Install Nginx → Start → Website files → Request → Response → Troubleshooting. Commands sudo dnf install -y nginx; sudo systemctl enable --now nginx; sudo nginx -t; curl localhost
