Sets the [Authorization Code Grant](https://aniapi.com/docs/oauth/authorization_code_grant) as the authentication's flow.

## Parameters

| Name | Type | Summary |
| --- | --- | --- |
| clientId | `String` | The AniAPI OAuthClient's id |
| clientSecret | `String` | The AniAPI OAuthClient's secret |
| redirectUri | `String` | The AniAPI OAuthClient's redirect uri |

## Usage

```csharp
AniAPI.Instance.UseAuthorizationCode("my_client_id", "my_client_secret", "my_client_redirect_uri");
```