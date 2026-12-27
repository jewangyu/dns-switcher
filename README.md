# DNS Switcher

Sends only the streaming sites you choose to your Smart DNS service (Getflix, Smart DNS Proxy and others) and keeps everything else on your normal DNS, using Windows' per-site DNS rules.

## Site list

[`groups.json`](groups.json) is the list of streaming sites and their domains that DNS Switcher uses. The app can check it for updates:

1. In DNS Switcher, open the panel, then **⋯ → Update site list…**
2. The address is filled in for you; click **Check**:

   ```
   https://raw.githubusercontent.com/jewangyu/dns-switcher/main/groups.json
   ```

The app shows every address that would be added, and changes nothing until you say yes. Version 2.1 and later also checks about once a week by itself and adds new addresses for the sites it knows. It never removes any.

### Format

An array of site groups:

```json
{ "Id": "netflix", "Name": "Netflix", "Category": "video", "Domains": ["netflix.com", "nflxvideo.net"] }
```

- `Id`: lowercase letters, digits and dashes. Existing ids update that site; new ids are added switched off.
- `Category`: `video` or `music`.
- `Domains`: each one also covers its subdomains (`netflix.com` covers `www.netflix.com`).

- `Related` (optional): sections of [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community) that belong to this site. New addresses there are added automatically.
- `Skip` (optional): addresses in those sections that are left out on purpose.
- `Test` (optional): addresses the app checks first to see whether your Smart DNS service reroutes the site.
- `Region` (optional): the heading the site appears under in the app.
- `Off` (optional): `true` means the site starts switched off.

Anything that doesn't pass these checks is ignored.
