# Real Estate Management System

A web application for listing, searching and managing properties for sale or rent. It was built by a team of four for a Computer Engineering course in Fall 2025-2026, planned and tracked with the **Kanban** method.

> This is a fork of the [team repository](https://github.com/AhmetSerdarErol/RealEstate-Project-25), kept on my profile to present my role in the project.

![Home page with property search](media/home-search.png)

## My role: project manager

- Set up the Trello board, distributed the work and followed it from backlog to delivery
- Prepared the feasibility report and the project plan
- Wrote user stories and usage scenarios together with our system analyst
- Contributed to the IEEE-style requirements document

## How we worked

The team tracked every task on a six-column Kanban board: Backlog, Analysis & Design, To Do, In Progress, Testing and Done. Cards were labeled as functional, non-functional, system or user requirements, or as documentation, and each had an owner.

![Kanban board during development](media/kanban-board.png)

## Features

- Property listings with photos, features, room count, heating type and location
- Search and filters by listing type, category, price range and room count
- Property, agent and address management
- Role-based access for admins and agents
- City, district and neighborhood import from a JSON file

![Property details page](media/property-details.png)

## Tech stack

| Area | Technologies |
|---|---|
| Backend | C#, ASP.NET Core MVC (.NET 10), cookie authentication |
| Data | SQL Server LocalDB, Entity Framework Core 10 |
| Process | Kanban, Trello |
| Analysis and documentation | UML diagrams, user stories, IEEE-style requirements document |

## Getting started

**Requirements:** Windows, .NET 10 SDK and SQL Server LocalDB.

```bash
git clone https://github.com/eminbadur/RealEstate-Project-25.git
cd RealEstate-Project-25/RealEstateSite
dotnet tool install --global dotnet-ef
dotnet ef database update
dotnet run
```

This is a course project. Its login system is simplified for demonstration and is not suitable for production use.

## Team

- [Emin Badur](https://github.com/eminbadur)
- [Neda Filiz Saygılı](https://github.com/nedasaygili)
- [Umut Akbaş](https://github.com/umutakbass)
- [Ahmet Serdar Erol](https://github.com/AhmetSerdarErol)
