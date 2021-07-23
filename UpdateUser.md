Updates an [User](https://aniapi.com/docs/resources/user#attributes).

Refer to [AniAPI docs](https://aniapi.com/docs/resources/user#update-an-user) for more informations.

**Need authentication!**

## Parameters

| Name | Type | Summary |
| --- | --- | --- |
| model | `User` | The user's model |

## Usage

```csharp
User model = new User()
{
  Id = 1,
  Localization = "it"
};
var result = await AniAPI.Instance.UpdateUser(model);
```