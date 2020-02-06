> ## Login | Login Settings
> **Use this section to provide/obtain a [Plex token](https://support.plex.tv/hc/en-us/articles/204059436-Finding-your-account-token-X-Plex-Token), and determine which server to get data from.**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/68888083-7cd09080-06d7-11ea-8778-647d229c32aa.png)

</details>

You can either:
1. **Use your Plex token** &mdash; provide a Plex token 
2. **Login with Plex** &mdash; login with your Plex credentials (they won't be saved, only the token that Plex returns)
3. **Attach to Ombi** &mdash; Ombi's Plex token will be used (shared) by the extension
- **Fill in Manager Settings with Ombi?** &mdash; if **Attach to Ombi** is successful the extension will proceed to fill in your remaining settings using Ombi's configuration
- **Select a server** &mdash; select the server you want the extension to query for media
  - **No Plex Server (GitHub)** &mdash; this is a special option that won't talk to any servers. This will force every query to return `false` (item not found)