# Finding an authentication token / X-Plex-Token

While not something most users will need to worry about, sometimes you may need to find the value for an account authentication token, which might be referred to as the `X-Plex-Token` value.

The most common reason you might need it is for debugging purposes when trying to access server endpoints or XML via URL. When you have the Plex Media Server signed into an account, the server always requires authenticated access, which is where the token comes in.

> **Tip!**: The method explained in this article will get you a token that is valid temporarily. If you’d like a permanent token, please [sign into your Plex account instead](/webtoplex/browser-extension/wiki/-Plex-login).

## Finding the Token
Finding a temporary token is pretty simple:

1. Sign into your Plex account in the [Plex Web App](https://app.plex.tv/desktop)
2. Browse to a library item and view the XML for it
> ![image](https://user-images.githubusercontent.com/8632548/71629337-2dc4b900-2bba-11ea-9b95-69e89400e523.png)
> ![image](https://user-images.githubusercontent.com/8632548/71629584-8ea0c100-2bbb-11ea-9910-d610fae0642f.png)
> ![image](https://user-images.githubusercontent.com/8632548/71629597-a2e4be00-2bbb-11ea-8d8a-14b2f63c4c9f.png)
3. Look in the URL and find the token as the `X-Plex-Token` value
> ![image](https://user-images.githubusercontent.com/8632548/71629287-e76f5a00-2bb9-11ea-8d92-1073f83a3562.png)

## Using the Token
If you’re accessing via a URL, you’ll need to pass it as a URL parameter. For instance:

```
http://localhost:32400/?X-Plex-Token=YOURTOKENVALUEHERE
http://localhost:32400/library/sections/1?X-Plex-Token=YOURTOKENVALUEHERE
http://192.168.1.12:32400/library/metadata/147?X-Plex-Token=YOURTOKENVALUEHERE
```

## Getting a New Token
In rare cases, you may find yourself wanting to invalidate an existing token so it no longer works and get a new one. This isn’t something most users will ever need to do.

The easiest way to do so is to go to your Plex [account profile](https://app.plex.tv/desktop#!/settings/account), choose to change your password, and check the `Sign out connected devices after password change` option when entering the new password.

This will invalidate all of your tokens and, as the setting name states, sign all of your apps (and any Plex Media Servers) out of your account. When you then sign back in, you’ll re-authenticate and get a new token.
