Deletes an [UserStory](https://aniapi.com/docs/resources/user_story#attributes).

Refer to [AniAPI docs](https://aniapi.com/docs/resources/user_story#delete-an-userstory) for more informations.

**Need authentication!**

## Parameters

| Name | Type | Summary |
| --- | --- | --- |
| id | `Int64` | The story's id |

## Usage

```csharp
var result = await AniAPI.Instance.DeleteUserStory(60);
```