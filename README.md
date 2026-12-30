<h1 align="center">MYAmie</h1>

<p align="center">
  <b>Meet people nearby, find local services, and share places worth visiting.</b><br>
  Final-year project · Bachelor of Computing, University of Greenwich (Da Nang) · 2025
</p>

<p align="center">
  <img alt=".NET 8" src="https://img.shields.io/badge/.NET_8-512BD4?logo=dotnet&logoColor=white">
  <img alt="React 19" src="https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
</p>

<p align="center">
  <img width="900" alt="MYAmie home page listing nearby services with search and category filters" src="https://storage.googleapis.com/buiminh-portfolio.firebasestorage.app/web/2a2f1306-ec0a-4441-bb62-437322588c36-myamie.webp">
</p>

> **Every line of code here was written by hand.** ChatGPT and Copilot were already around when I built this. I chose not to use them, because I wanted to understand each layer myself, from the database schema to the deployment.

## At a glance

| | |
| --- | --- |
| **API** | 49 REST endpoints in 13 controllers, plus a SignalR chat hub |
| **Tests** | 125 xUnit tests on the service layer, 46 Playwright tests on the web app |
| **Services** | Web app, API and background worker, each with its own Dockerfile |
| **Roles** | User, Business and Admin, checked in both the API and the web routes |

## What it does

- **Find people nearby.** Filter by interest within a radius of up to 15 km, using the browser's location.
- **Make friends, then chat.** Send, accept or cancel friend requests. Real-time messages are only open between friends.
- **Discover services.** Businesses have their own profile, opening hours, ratings and reviews they can reply to.
- **Share places.** Post spots with photos, a city and categories so others can find them.
- **Run the platform.** Admins manage users and places, and queue marketing emails for the worker to send.

## Architecture

<p align="center">
  <img width="1000" alt="Architecture: NGINX on AWS EC2 in front of the Dockerised web app, API and worker, with Redis, PostgreSQL, Secrets Manager and a GitHub Actions pipeline" src="https://github.com/user-attachments/assets/4c051555-ff41-41fa-84a7-750d1e44dbe9">
</p>

The backend is a layered .NET solution. Each project has one job:

| Project | Responsibility |
| --- | --- |
| `WebAPI` | Controllers, chat hub, authentication, caching, rate limiting |
| `BLL` | Business rules, one service per feature |
| `DAL` | EF Core, repositories, unit of work, migrations |
| `Common` | DTOs, view models, validators, object mapping |
| `Models` | Database entities |
| `Utility` | Hashing, dates, geography and text helpers |
| `WorkerService` | Background email delivery |
| `Tests` | Unit tests for the service layer |

## Engineering details

- **Caching as an attribute.** Adding `[Cache(3600)]` to an endpoint stores its response in Redis, keyed by path and sorted query string. Controllers stay free of caching code. See [`CacheAttribute`](backend/WebAPI/Attributes/CacheAttribute.cs).
- **Real-time chat with rules.** The hub reads the sender from the JWT, checks the friendship, saves the message, and only then delivers it. See [`ChatHub`](backend/WebAPI/Hubs/ChatHub.cs).
- **Password storage.** PBKDF2 with SHA-256, 100,000 iterations, a random salt per user, and constant-time comparison. See [`PasswordUtils`](backend/Utility/PasswordUtils.cs).
- **Sessions that renew themselves.** Short-lived access tokens are refreshed by the web client, and refresh tokens can be revoked.
- **Search without accents.** Vietnamese text is stored in a normalised form, so typing "ca phe" finds "Cà phê".
- **Safer uploads.** Images are checked by extension, MIME type and actual content, then resized on the server.
- **Email that does not block the API.** A separate worker sends campaigns with at most 10 messages in flight, so one failure does not stop the rest.
- **Secrets stay out of the image.** In production, settings load from AWS Secrets Manager at startup.
- **Self-registering setup.** Each concern (JWT, Redis, rate limiting) has its own installer class, which keeps `Program.cs` short.

## Tech stack

| Area | Tools |
| --- | --- |
| **Backend** | ASP.NET Core 8, EF Core, SignalR, FluentValidation, AutoMapper, Serilog |
| **Web** | React 19, TypeScript, Vite, Tailwind CSS 4, TanStack Query, Redux Toolkit, Zod |
| **Mobile** | React Native, Expo, NativeWind |
| **Data** | PostgreSQL, Redis |
| **Testing** | xUnit, FakeItEasy, FluentAssertions, Playwright |
| **Delivery** | Docker, NGINX, AWS EC2, AWS Secrets Manager, GitHub Actions, SonarCloud, Slack alerts |

The CI workflows live in the [`myamie_backend`](https://github.com/buiminhdn/myamie_backend/tree/HEAD/.github/workflows) repository: build, test and SonarCloud analysis, then Docker images pushed to Docker Hub.

## Run it locally

You need Docker and Node.js 20. The API runs inside the .NET 8 SDK container, so the SDK itself is optional.

**1. Start PostgreSQL and Redis**

```bash
docker network create myamie
docker run -d --name myamie-db --network myamie -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=myamie postgres:16
docker run -d --name myamie-redis --network myamie redis:7
```

**2. Add `backend/WebAPI/appsettings.Development.json`**

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=myamie-db;Database=myamie;Username=postgres;Password=postgres"
  },
  "RedisOption": { "Enabled": true, "ConnectionString": "myamie-redis:6379" },
  "JwtOption": {
    "Issuer": "myamie",
    "Audience": "myamie",
    "SecretKey": "replace-with-a-random-string-of-32-characters-or-more",
    "ExpireMin": 30
  },
  "RateLimitOptions": { "TokenLimit": 100, "TokensPerPeriod": 100, "ReplenishmentPeriod": 10, "QueueLimit": 10 },
  "MailerSend": { "ApiToken": "your-token", "SenderName": "MYAmie", "SenderEmail": "you@example.com" }
}
```

**3. Start the API**

This applies the migrations, then serves the API on port 5225.

```bash
cd backend
docker run --rm -it --network myamie -p 5225:5225 \
  -v "$PWD":/src -w /src -e ASPNETCORE_ENVIRONMENT=Development \
  mcr.microsoft.com/dotnet/sdk:8.0 bash -c '
    dotnet tool install --global dotnet-ef --version "8.*" &&
    ~/.dotnet/tools/dotnet-ef database update --project DAL --startup-project WebAPI &&
    dotnet run --project WebAPI --urls http://0.0.0.0:5225'
```

Swagger is at `http://localhost:5225/swagger`.

**4. Start the web app**

Create `frontend/.env`:

```bash
VITE_BASE_URL=http://localhost:5225/api
VITE_CHAT_URL=http://localhost:5225/chat
VITE_BASE_URL_IMAGE=http://localhost:5225/uploads
```

```bash
cd frontend
npm ci
npm run dev
```

**Tests**

```bash
# unit tests, from backend/ (needs the .NET 8 SDK)
dotnet test

# end-to-end tests, from frontend/ (needs the API and web app running)
npx playwright install
npx playwright test
```

## Project status

The API and web app cover the full feature set. The mobile app has its screens and navigation in place and currently shows sample data.

If I picked it up again, I would:

- move the distance search into the database with PostGIS, instead of filtering in memory
- connect the mobile app to the API
- split the web bundle by route for a faster first load

## Author

**Bui Quang Minh** · [Portfolio](https://buiminh.com) · [LinkedIn](https://linkedin.com/in/buiminhdn) · [GitHub](https://github.com/buiminhdn)
