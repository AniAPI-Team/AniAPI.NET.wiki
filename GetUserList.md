Returns a list of [User](https://aniapi.com/docs/resources/user#attributes) objects filtered.

## Parameters

| Name | Type | Summary |
| --- | --- | --- |
| filter | `UserFilter` | The request's filter |

## UserFilter

| Name | Type | Optional | Summary |
| --- | --- | --- | --- |
| Username | `String` | Yes | The user's username to search |
| Email | `String` | Yes | The user's email to search |

## Usage

```csharp
UserFilter filter = new UserFilter()
{
  Username = "Daz",
  Sort = new Dictionary<string, SortDirectionEnum>()
  {
    { "username", SortDirectionEnum.ASCENDING }
  }
};

var result = await AniAPI.Instance.GetUserList(filter);
```