Sets the [Implicit Grant](https://aniapi.com/docs/oauth/implicit_grant) as the authentication's flow.

## Parameters

| Name | Type | Summary |
| --- | --- | --- |
| clientId | `String` | The AniAPI OAuthClient's id |
| redirectUri | `String` | The AniAPI OAuthClient's redirect uri |

## Usage

```csharp
AniAPI.Instance.UseImplicitGrant("my_client_id", "my_client_redirect_uri");
```