Returns a [Genre](https://aniapi.com/docs/resources/resource#genres) object by its unique identifier.

## Parameters

| Name | Type | Summary |
| --- | --- | --- |
| version | `String` | The genres' resource version |

## Usage

```csharp
var result = await AniAPI.Instance.GetGenres();
```