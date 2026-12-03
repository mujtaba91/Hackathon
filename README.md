# Hackathon: developer matchmaking API

Built during a Ramadan hackathon (March 2025). An ASP.NET Core 8 REST API where developers list their skills, connect with each other, chat, form project rooms, and ask Gemini to suggest open-source projects that fit them or their team.

## Features

- **Users and skills:** profiles, skills per user, find users by skill, paginated search with filters.
- **Connections:** send, accept or cancel connection requests; the database rejects duplicate A→B / B→A pairs.
- **Messages and rooms:** one-to-one conversations and group rooms with members.
- **Invitations:** invite users to rooms, with sent and received lists.
- **AI suggestions:** `POST /api/AiIntegration/{userId}/SuggestOpenSourceProjects` and `/{roomId}/SuggestRoomProject` build a prompt from the user's or the team's skills and ask Gemini for matching projects and a team plan.
- **Auth:** JWT bearer tokens.

## Architecture

```mermaid
flowchart LR
    C[Client] --> P["PresentationLayer<br/>controllers, JWT, Swagger"]
    P --> B["BusinessLayer<br/>services, Gemini client"]
    B --> D["DataAccessLayer<br/>repositories, Dapper"]
    D --> DB[(PostgreSQL / Supabase)]
    B --> G[Gemini API]
```

Database schema: [`schema.sql`](schema.sql)

![Database schema](supabase-schema.png)

## Run it

Needs the .NET 8 SDK and a PostgreSQL database.

```sh
psql "<your connection string>" -f schema.sql

cd PresentationLayer
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=...;Database=...;Username=...;Password=..."
dotnet user-secrets set "Jwt:Key" "<random string, 32+ characters>"
dotnet user-secrets set "OpenAI:Key" "<Gemini API key>"
dotnet run
```

Swagger UI is at `/swagger`. In production, set the same values as environment variables: `ConnectionStrings__DefaultConnection`, `Jwt__Key`, `OpenAI__Key`.

## Stack

C#, ASP.NET Core 8, Dapper, Npgsql, PostgreSQL (Supabase), JWT, Gemini API, Swagger.
