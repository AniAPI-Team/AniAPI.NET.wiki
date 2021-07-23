Starts the authentication's flow.
Has a timeout of `3` minutes to complete the process and retrieve a token.

**If no authentication's flow type has been selected, it throws an error!**

## Parameters

No parameters

## Usage

```csharp
string myToken = await AniAPI.Instance.Login();
```