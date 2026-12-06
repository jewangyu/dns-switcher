# DNS Switcher

Sends only the streaming sites you choose to your Smart DNS service (Getflix, Smart DNS Proxy and others) and keeps everything else on your normal DNS, using Windows' per-site DNS rules.

## Site list

[`groups.json`](groups.json) is the list of streaming sites and their domains that DNS Switcher uses. The app can check it for updates:

1. In DNS Switcher, open the panel, then **⋯ → Update site list…**
2. The address is filled in for you; click **Check**:

   ```
   https://raw.githubusercontent.com/jewangyu/dns-switcher/main/groups.json
   ```

The app shows every domain that would be added or removed, and changes nothing until you say yes. After that it checks about once a week and only tells you when there's an update.

### Format

An array of site groups:

```json
{ "Id": "netflix", "Name": "Netflix", "Category": "video", "Domains": ["netflix.com", "nflxvideo.net"] }
```

- `Id`: lowercase letters, digits and dashes. Existing ids update that site; new ids are added switched off.
- `Category`: `video` or `music`.
- `Domains`: each one also covers its subdomains (`netflix.com` covers `www.netflix.com`).

Anything that doesn't pass these checks is ignored.
