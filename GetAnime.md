Returns an [Anime](https://aniapi.com/docs/resources/anime#attributes) object by its unique identifier.

## Parameters

| Name | Type | Summary |
| --- | --- | --- |
| id | `Int64` | The anime's id |

## Usage

```csharp
var result = await AniAPI.Instance.GetAnime(11);
```