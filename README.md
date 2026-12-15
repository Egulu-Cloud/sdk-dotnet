# Egulu.Sdk (.NET)

Typed .NET client for the Egulu Cloud HTTP API (`/v1`), generated from OpenAPI 3.1 with Kiota and AOT-compatible helpers.

## Install

Download [Egulu.Sdk.0.1.0.nupkg](https://github.com/Egulu-Cloud/sdk-dotnet/releases/download/v0.1.0/Egulu.Sdk.0.1.0.nupkg) into a local `packages` directory. From a .NET 10 project, add the package and restore its dependencies from your configured feeds.

```sh
dotnet add package Egulu.Sdk --version 0.1.0 --no-restore
dotnet restore -p:RestoreAdditionalProjectSources=./packages
```

## Quickstart

```csharp
using Egulu.Sdk;
var token = Environment.GetEnvironmentVariable("PLAT_ACCESS_TOKEN")
    ?? throw new InvalidOperationException("Set PLAT_ACCESS_TOKEN before running this example.");
var client = SdkClient.Create(new Uri("https://api.egulu.cloud"), token);
var response = await client.V1.Locations.GetAsync();
Console.WriteLine(response?.Locations?.Count);
```

Long-running operations can be awaited with `await client.WaitForAsync(operationName, calls: 20, cancellationToken)`.

## Licence

Licensed under the Apache License, Version 2.0 (`Apache-2.0`). See `LICENSE`.

## Downloads and support

[Version 0.1.0](https://github.com/Egulu-Cloud/sdk-dotnet/releases/tag/v0.1.0) includes SHA-256 checksums and a software bill of materials. Download the assets and SHA256SUMS into one directory and run `sha256sum -c SHA256SUMS` on Linux to check the files.

[Developer guide](https://egulu.cloud/developers) · [API reference](https://docs.egulu.cloud/api/) · [Report a problem](https://github.com/Egulu-Cloud/sdk-dotnet/issues) · [Private support](https://egulu.cloud/contact)

Keep tokens, personal information and project data out of public issues.
