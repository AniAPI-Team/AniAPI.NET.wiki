## Installation

Before start using **AniAPI.NET** library, you need to add it to your project.

### Package manager

```
PM> Install-Package AniAPI.NET
```

### .NET CLI

```
> dotnet add package AniAPI.NET
```

## Usage

`AniAPI` is a *singleton* class, you just need to call the `Instance` getter.

```csharp
IAniAPI myInstance = AniAPI.Instance;
```
