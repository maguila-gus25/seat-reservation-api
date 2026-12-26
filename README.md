# Seat Reservation API

Two people click the same seat at the same time. Only one of them can get it, and someone who gives up during payment cannot hold it forever.

This API will guarantee that each seat is sold only once, even with many requests at the same moment. A reservation will hold a seat for 10 minutes and then release it.

**Status:** work in progress. Only the health check works today.

## Run it

Requires the .NET 10 SDK.

```bash
dotnet run --project src/Api --urls http://localhost:5080
curl http://localhost:5080/health
```

## Planned stack

ASP.NET Core, EF Core, SQL Server, xUnit, Docker and GitHub Actions.
