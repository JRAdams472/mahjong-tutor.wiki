# Getting Started

```powershell
docker compose up --build
```

Then open `http://localhost:8420` — or `http://<your-LAN-IP>:8420` from another machine on the network.

The stack brings up Postgres automatically and applies migrations at startup. `POSTGRES_PASSWORD` defaults to `mahjong` — override it via env if the box is shared.

First thing to do: open **Cards**, click **Load sample card** (a synthetic practice card), or import/paste your real card's JSON, then **Set active**.

To develop against `dotnet run` instead of the app container:

```powershell
docker compose up -d postgres   # database only
dotnet run --project src/MahjongTutor.Server
```

EF Core needs the `dotnet-ef` tool for new migrations: `dotnet tool install --global dotnet-ef`.
