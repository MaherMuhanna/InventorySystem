# Inventory System

An inventory system for a supermarket company with one main warehouse and three branches.
It helps the warehouse manager to view stock levels and low stock, track damaged and expired items, keep supplier contact details, and record goods received from suppliers.

## User Stories

1. As a warehouse manager, I want to view stock quantities and low stock, so that I know what to order.
2. As a warehouse manager, I want to separate damaged items from expired items, so that I can return them to the supplier when possible.
3. As a warehouse manager, I want to save each supplier's company, sales rep, phone numbers and products, so that I can contact them quickly when I order.

Stories 4 and 5 are not part of the MVP, so the numbers skip to 6.

6. As a warehouse manager, I want to record goods received from a supplier with the accepted, damaged and missing quantities, so that stock stays accurate and I can claim the difference from the supplier.

## Design

Entity diagram: [entities.drawio](docs/entities.drawio) (open it with [draw.io](https://app.diagrams.net))

## How I Worked

I used AI as a simulated client to get the requirements, and as a mentor to ask me questions and review my work.
I chose the MVP stories, then designed the entities and relationships from them, one story at a time.

## Status

Design stage. Stories 1, 2, 3 and 6 are designed. No code yet.

Planned stack: ASP.NET Core Web API, MVC, EF Core, SQL Server.
