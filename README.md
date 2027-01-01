# Inventory System

An inventory system for a supermarket company with one main warehouse and three branches.
It helps the warehouse manager to view stock levels and low stock, track damaged and expired items, keep supplier contact details, record goods received from suppliers, send shipments to branches, and record monthly stock counts.
It also helps branch managers to request goods from the warehouse, confirm the quantities that arrived, record monthly stock counts, cancel wrong invoices, and get alerts about low stock and items that expire soon.

## User Stories

1. As a warehouse manager, I want to view stock quantities and low stock, so that I know what to order.
2. As a warehouse manager, I want to separate damaged items from expired items, so that I can return them to the supplier when possible.
3. As a warehouse manager, I want to save each supplier's company, sales rep, phone numbers and products, so that I can contact them quickly when I order.

Stories 4 and 5 are not part of the MVP, so the numbers skip to 6.

6. As a warehouse manager, I want to record goods received from a supplier with the accepted, damaged and missing quantities, so that stock stays accurate and I can claim the difference from the supplier.
7. As a warehouse manager, I want to send a shipment to a branch based on its request, so that it is deducted from the warehouse and marked as in transit to the branch.
8. As a warehouse manager, I want to record a stock count at the end of every month, so that we find differences between the system and the shelf.
9. As a warehouse manager, I want to set a minimum quantity for each product in the warehouse, so that I order from the supplier before it runs out.
10. As a branch manager, I want to check that the goods arrived complete, so that there is no unexplained shortage.

Story 11 is not part of the MVP, so the numbers skip to 12.

12. As a branch manager, I want to get an alert about items in my branch that expire within a week, so that I can act before they go bad.
13. As a branch manager, I want to set a minimum quantity for each product in my branch, so that I get an alert when stock drops below it and order before it runs out.

Story 14 is not part of the MVP, so the numbers skip to 15.

15. As a branch manager, I want to send a goods request to the warehouse, so that I can refill what is missing in my branch.
16. As a branch manager, I want to confirm a warehouse shipment with the quantities that actually arrived, so that any difference between sent and received is visible.
17. As a branch manager, I want to record a stock count at the end of every month, so that we find differences between the system and the shelf.
18. As a branch manager, I want to cancel invoices that have a problem or a mistake, so that stock and sales stay correct.

## Design

Entity diagram: [entities.drawio](docs/entities.drawio) (open it with [draw.io](https://app.diagrams.net))

## How I Worked

I used AI as a simulated client to get the requirements, and as a mentor to ask me questions and review my work.
I chose the MVP stories, then designed the entities and relationships from them, one story at a time.

## Status

Design stage. Stories 1, 2, 3, 6, 7, 8, 9, 10, 12, 13, 15, 16, 17 and 18 are designed. No code yet.

Planned stack: ASP.NET Core Web API, MVC, EF Core, SQL Server.
