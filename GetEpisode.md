Returns an [Episode](https://aniapi.com/docs/resources/episode#attributes) object by its unique identifier.

## Parameters

| Name | Type | Summary |
| --- | --- | --- |
| id | `Int64` | The episode's id |

## Usage

```csharp
var result = await AniAPI.Instance.GetEpisode(14);
```