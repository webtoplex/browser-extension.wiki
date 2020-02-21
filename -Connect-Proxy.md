> ## Connection Settings | Proxy Settings
> **Use this section to control the extension's proxy connection settings**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/74992276-d77b3600-5404-11ea-85ac-e4fa350f8659.png)

</details>

- **Force Secure Connections** &mdash; forces all insecure (HTTP) connections to be proxied through HTTPS.
- **Proxy URL & Syntax** &mdash; specify the proxy URL (and syntax) to use
  - `{url}` OR `{raw-url}` &mdash; the URL of the page, without any changes
  - `{enc-url}` OR `{encode-url}` &mdash; encodes the URL (i.e. all " " become "%20")
  - `{b64-url}` OR `{base64-url}` &mdash; encodes the URL using [Base-64](https://en.wikipedia.org/wiki/Base64) (`btoa`)
- **Proxy Headers** &mdash; specify the headers to pass to the proxy
  - `Header="Value"`
  - `Header=Value`
  - `Header=@property` (allows basic parsing of objects, where `@` represents `top`/`window`)
    - e.g. `Origin=@location.origin` (`https://github.com`)
  - `Header=@{...}` &mdash; returns the same values as the **Proxy URL & Syntax** section
- **Native Proxy Settings** &mdash; your computer's network settings (Windows only)
