Updates an [UserStory](https://aniapi.com/docs/resources/user_story#attributes).

Refer to [AniAPI docs](https://aniapi.com/docs/resources/user_story#update-an-userstory) for more informations.

**Need authentication!**

## Parameters

| Name | Type | Summary |
| --- | --- | --- |
| model | `UserStory` | The story's model |

## Usage

```csharp
UserStory model = new UserStory()
{
  Id = 60,
  AnimeId = 11,
  UserId = 1,
  Status = UserStoryStatusEnum.PAUSED,
  CurrentEpisode = 897
};
var result = await AniAPI.Instance.UpdateUserStory(model);
```