Returns a list of [Song](https://aniapi.com/docs/resources/song#attributes) objects filtered.

## Parameters

| Name | Type | Summary |
| --- | --- | --- |
| filter | `SongFilter` | The request's filter |

## SongFilter

| Name | Type | Optional | Summary |
| --- | --- | --- | --- |
| AnimeId | `Int64` | Yes | The song's anime to search |
| Title | `String` | Yes | The song's title to search |
| Artist | `String` | Yes | The song's artist to search |
| Year | `Int32` | Yes | The song's release year to search |
| Season | `AnimeSeasonEnum` | Yes | The song's release season to search |
| Type | `SongTypeEnum` | Yes | The song's type to search |

## Usage

```csharp
SongFilter filter = new SongFilter()
{
  AnimeId = 10,
  Type = SongTypeEnum.OPENING,
  Sort = new Dictionary<string, SortDirectionEnum>()
  {
    { "year", SortDirectionEnum.DESCENDING },
    { "season", SortDirectionEnum.ASCENDING }
  }
};

var result = await AniAPI.Instance.GetSongList(filter);
```