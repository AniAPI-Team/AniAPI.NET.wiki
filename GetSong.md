Returns a [Song](https://aniapi.com/docs/resources/song#attributes) object by its unique identifier.

## Parameters

| Name | Type | Summary |
| --- | --- | --- |
| id | `Int64` | The song's id |

## Usage

```csharp
var result = await AniAPI.Instance.GetSong(2);
```