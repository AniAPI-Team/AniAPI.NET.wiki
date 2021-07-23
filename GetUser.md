Returns an [User](https://aniapi.com/docs/resources/user#attributes) object by its unique identifier.

## Parameters

| Name | Type | Summary |
| --- | --- | --- |
| id | `Int64` | The user's id |

## Usage

```csharp
var result = await AniAPI.Instance.GetUser(2);
```