Returns an [UserStory](https://aniapi.com/docs/resources/user_story#attributes) object by its unique identifier.

**Need authentication!**

## Parameters

| Name | Type | Summary |
| --- | --- | --- |
| id | `Int64` | The story's id |

## Usage

```csharp
var result = await AniAPI.Instance.GetUserStory(1);
```