# FocusKit

FocusKit is a calm focus ritual app from Charis Technologie. **Open less. Focus more.**

Choose one task, put your phone away, focus for 25 minutes, and close the day in a few quiet lines. The app is all you need: there is no box or physical kit.

## Free and Plus

| | Free | FocusKit Plus |
|---|---|---|
| Focus sessions | 2 a day | Unlimited |
| History | Last 3 days | All of it, backed up to your account |
| 14-day focus program, Focus Garden, daily check-in | Yes | Yes |
| Shutdown Ritual, weekly plan, repeating plans, weekly report, themes | No | Yes |

There are no ads. Plus is an optional subscription, monthly or yearly. Organizations can give their team access with single-use codes.

## Pages

| Page | Source | Address after deploy |
|---|---|---|
| Home | [`public/index.html`](public/index.html) | https://focuskit-ef274.web.app |
| [Privacy Policy](privacy.md) | [`public/privacy.html`](public/privacy.html) | https://focuskit-ef274.web.app/privacy |
| [Terms of Service](terms.md) | [`public/terms.html`](public/terms.html) | https://focuskit-ef274.web.app/terms |
| [Support](support.md) | [`public/support.html`](public/support.html) | https://focuskit-ef274.web.app/support |
| [Account deletion](account-deletion.md) | [`public/account-deletion.html`](public/account-deletion.html) | https://focuskit-ef274.web.app/account-deletion |

The app and the store forms use the addresses in the last column. Each page is in Turkish and English.

## Publish

```
firebase deploy --only hosting --project focuskit-ef274
```

This publishes the `public/` folder and nothing else. The app repository holds the same `public/` folder and publishes to the same addresses, so change both when the text changes. The `.md` files here repeat the same text for reading on GitHub.

See also the [changelog](CHANGELOG.md).

## Contact

focuskit.support@gmail.com
