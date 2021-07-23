Deletes an [User](https://aniapi.com/docs/resources/user#attributes).

Refer to [AniAPI docs](https://aniapi.com/docs/resources/user#delete-an-user) for more informations.

**Need authentication!**

## Parameters

| Name | Type | Summary |
| --- | --- | --- |
| id | `Int64` | The user's id |

## Usage

```csharp
var result = await AniAPI.Instance.DeleteUser(1);
```