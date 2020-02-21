> ## Search Settings
> **Use this section to control how the extension searches for media**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/74992311-eeba2380-5404-11ea-919e-07f157d10e69.png)

</details>

- **Loose Searching** &mdash; if enabled the extension will attempt to match media using [RegExps](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp) when it has exhausted all other search methods
  - **Searching Sensitivity** &mdash; if **Loose Searching** is enabled, how strict should the match be before being accepted?
- **Manager Searching** &mdash; if enabled, the extension will search your managers (if applicable) for media IDs
- **ID Fetching Mode** &mdash; if enabled (**ALL**), when a page loads the extension will ask for all IDs from every Manager installed. Otherwise, it will simply cache a small amount of IDs.
