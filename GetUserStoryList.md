Returns a list of [UserStory](https://aniapi.com/docs/resources/user_story#attributes) objects filtered.

**Need authentication!**

## Parameters

| Name | Type | Summary |
| --- | --- | --- |
| filter | `UserStoryFilter` | The request's filter |

## UserStoryFilter

| Name | Type | Optional | Summary |
| --- | --- | --- | --- |
| AnimeId | `Int64` | Yes | The story's anime to search |
| UserId | `Int64` | Yes | The story's user to search |
| Status | `UserStoryStatusEnum` | Yes | The story's status to search |
| Synced | `Boolean` | Yes | The story's synchronization state to search |

## Usage

```csharp
UserStoryFilter filter = new UserStoryFilter()
{
  AnimeId = 11,
  UserId = 1,
  Sort = new Dictionary<string, SortDirectionEnum>()
  {
    { "anime_id", SortDirectionEnum.ASCENDING }
  }
};

var result = await AniAPI.Instance.GetUserStoryList(filter);
```