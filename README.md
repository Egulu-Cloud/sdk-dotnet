# Egulu Cloud SDK for .NET

[![Release v0.1.0](docs/release.svg)](https://github.com/Egulu-Cloud/sdk-dotnet/releases/tag/v0.1.0) [![.NET · 10](docs/runtime.svg)](#install) [![Apache License 2.0](docs/license.svg)](LICENSE)

Use typed C# request builders to query Egulu Cloud and work with the response in a .NET application.

[**Install**](#install) &nbsp; · &nbsp; [First request](#count-available-locations) &nbsp; · &nbsp; [Documentation](https://egulu.cloud/developers) &nbsp; · &nbsp; [API reference](https://docs.egulu.cloud/api/) &nbsp; · &nbsp; [Issues](https://github.com/Egulu-Cloud/sdk-dotnet/issues)

[![C# example — var result = await client .V1.Locations.GetAsync();](docs/example.png)](#count-available-locations)

## Install

Download [Egulu.Sdk.0.1.0.nupkg](https://github.com/Egulu-Cloud/sdk-dotnet/releases/download/v0.1.0/Egulu.Sdk.0.1.0.nupkg) into a local `packages` directory. From a .NET 10 project, add the package and restore its dependencies from your configured feeds.

```sh
dotnet add package Egulu.Sdk --version 0.1.0 --no-restore
dotnet restore -p:RestoreAdditionalProjectSources=./packages
```

## Count available locations

Supply a short-lived Egulu access token through the `PLAT_ACCESS_TOKEN` environment variable in the process running the example. Keep the token out of source files and logs.

Replace `Program.cs` in a console application with the following code.

```csharp
using Egulu.Sdk;

var token = Environment.GetEnvironmentVariable("PLAT_ACCESS_TOKEN");
if (string.IsNullOrWhiteSpace(token))
    throw new InvalidOperationException("Set PLAT_ACCESS_TOKEN before running this example.");

var client = SdkClient.Create(new Uri("https://api.egulu.cloud"), token);
var result = await client.V1.Locations.GetAsync();
Console.WriteLine($"Available locations: {result?.Locations?.Count ?? 0}");
```

Run `dotnet run --no-restore`. The program prints the number of locations returned by `GET /v1/locations`. It creates no resources.

## Work with the SDK

The client exposes Kiota request builders. Use IntelliSense on `client.V1` to discover operations. For cancellable requests, pass a `CancellationToken` to `GetAsync` using the `cancellationToken` parameter.

- **Restore cannot find Egulu.Sdk** — Check that `packages/Egulu.Sdk.0.1.0.nupkg` exists relative to the project directory. Keep your usual NuGet sources available for dependencies.
- **The API returns 401** — Supply a fresh access token to the application process. Do not log the token.

[.NET SDK reference](https://docs.egulu.cloud/sdk/index.html)

## Releases and support

The [v0.1.0 release](https://github.com/Egulu-Cloud/sdk-dotnet/releases/tag/v0.1.0) includes [SHA-256 checksums](SHA256SUMS) and software bills of materials in SPDX format. This project uses the [Apache License 2.0](LICENSE).

- [Report a client issue](https://github.com/Egulu-Cloud/sdk-dotnet/issues) with your SDK version and .NET version. Include a minimal example using sample data.
- For help with your account or project, email [support@egulu.cloud](mailto:support@egulu.cloud).
- Report vulnerabilities privately to [security@egulu.cloud](mailto:security@egulu.cloud). Keep tokens, personal information and project details out of public issues.

[Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Security](SECURITY.md) · [Egulu Cloud](https://egulu.cloud/)
