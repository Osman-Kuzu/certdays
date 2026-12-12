# certdays

Certificate expiry checks become hard to reproduce when they depend on the current clock. certdays reads local not-after output against an explicit reference date.

```
dotnet run --project Tool.csproj -- certificate.txt 2026-12-01T00:00:00Z 14
```

```
days: 9
```

The input is a local text file containing not-after=ISO-8601. It prints days remaining and exits 1 below the supplied limit.

```
dotnet run --project tests/tests.csproj
```

.NET 8 and the base class library only.

What is not built yet is in [ROADMAP.md](ROADMAP.md): PEM parsing, certificate chains, and a current-date mode.
