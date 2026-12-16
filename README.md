# NERCS — Neighborhood Emergency Response Coordination System

ASP.NET Core Web API (.NET 10) + EF Core SQL Server + Vanilla HTML/JS/Tailwind frontend with 7 role-based dashboards.

## Roles
- Resident
- Responder
- Coordinator
- Community Leader
- Dispatcher
- Field Medic
- Administrator

## Tech Stack
- ASP.NET Core (.NET 10)
- Entity Framework Core + SQL Server (LocalDB) — database `NERCS_DB`
- JWT authentication + bcrypt password hashing
- Vanilla JavaScript + Tailwind CSS
- Leaflet 1.9.4 (OpenStreetMap)
- Swashbuckle.AspNetCore 9.0.6 (Swagger UI)
- Lucide icons

## How to run
1. Open `NERCS.API.slnx` in Visual Studio 2022
2. Press **F5**
3. Open `https://localhost:7243`
4. Swagger: `https://localhost:7243/swagger`

## Demo accounts (auto-seeded on first run)
| Role | Email | Password |
|---|---|---|
| Administrator | admin@nercs.rw | Admin@123 |
| Coordinator | coordinator@nercs.rw | Coord@123 |
| Community Leader | leader@nercs.rw | Leader@123 |
| Responder | responder@nercs.rw | Respond@123 |
| Responder (Medical) | medical@nercs.rw | Medical@123 |
| Dispatcher | dispatcher@nercs.rw | Dispatcher@123 |
| Field Medic | medic@nercs.rw | Medic@123 |
| Resident | resident@nercs.rw | Resident@123 |

## Author
MUYOBOKE Emmanuel — ID 26227  
Software Engineering — Adventiste University of Central Africa  
Course: Software Testing Techniques — Lecturer: Adonai
