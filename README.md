# Real Estate Management System

A web application for listing, searching and managing properties for sale or rent. It was built by a team of four for a Computer Engineering course in Fall 2025-2026, planned and tracked with the **Kanban** method.

> This is a fork of the [team repository](https://github.com/AhmetSerdarErol/RealEstate-Project-25), kept on my profile to present my role in the project.

## My role: project coordination and analysis

- Managed the Kanban process and kept the team's work organized on a Trello board
- Prepared the use case diagrams
- Contributed to the project documentation

The application code was written by my teammates.

## Features

- Property listings with photos, features, room count, heating type and location
- Search and filters by listing type, category, price range and room count
- Property, agent and address management
- Role-based access for admins and agents
- City, district and neighborhood import from a JSON file

## Tech stack

| Area | Technologies |
|---|---|
| Backend | C#, ASP.NET Core MVC (.NET 10), cookie authentication |
| Data | SQL Server LocalDB, Entity Framework Core 10 |
| Process | Kanban, Trello |
| Analysis and documentation | UML (use case, sequence, class and state diagrams), IEEE standards |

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
