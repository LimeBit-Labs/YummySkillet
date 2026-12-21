# Privacy

YummySkillet (Со сковороды) is an unofficial client for your own [Mealie](https://mealie.io) server.

- **No LimeBit Labs servers.** The app has no accounts, analytics or tracking of ours, and sends nothing to us.
- **Stored only on your phone.** Your server addresses, sign-in token, recipes, photos, shopping lists, meal plans and
  preferences stay on the device. Sign-in data is kept encrypted. **Sign out** removes the saved data.
- **Direct communication only with your Mealie server.** Apart from update checks (below), the app talks only to the
  address(es) you enter, to sync recipes, lists and meal plans. Whoever runs that server controls the data stored there.
- **Update checks.** The app contacts `raw.githubusercontent.com` and `github.com` (downloads may be served from GitHub's
  own download hosts) solely to check for and download
  app updates (`version.json` and the APK). No Mealie server address, token or user data is ever sent in these
  requests. You can set the check frequency, or turn it off, in **Settings → About**; **Check now** always works.
- **Offline-Only Mode** (optional) keeps your whole library on the phone and makes **no requests to any Mealie server**:
  there is no sign-in, no sync and no remote photo loading. The only network traffic the app can then make is the
  optional update check described above. You can switch to a Mealie server, or back, at any time in **Settings**.
- **Backups you create.** **Export recipes** writes a ZIP file (recipes as text and cover photos) to a location you
  choose, and **Import recipes** reads one you choose, through Android's file picker. The app does not upload, store or
  send these files anywhere; only you decide where they go. They are not encrypted, so keep them somewhere you trust.
- **Demo Mode** is offline: sample data is held in memory only, makes no Mealie requests and no automatic update checks (only a manual **Check now** contacts GitHub), and is discarded when you
  close the app or leave the demo.

**Contact:** open an issue at [GitHub Issues](https://github.com/LimeBit-Labs/YummySkillet/issues).
