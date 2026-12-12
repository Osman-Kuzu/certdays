# certdays

Certificate expiry checks become hard to reproduce when they depend on the current clock. certdays reads local not-after output against an explicit reference date.

```
dotnet run --project Tool.csproj -- certificate.txt 2026-12-01T00:00:00Z 14
```

```
days: 9
```

## How it works

certdays reads `not-after=ISO-8601` lines from a local text file, subtracts the reference date supplied on the command line, and prints the remaining whole days. It exits with status 1 when the result falls below the limit, which makes the same check repeatable in a scheduled job or test because the reference date is explicit.

```
dotnet run --project tests/tests.csproj
```

.NET 8 and the base class library only.

Further work is tracked in [ROADMAP.md](ROADMAP.md).
