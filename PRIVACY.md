# Privacy

YummySkillet (Со сковороды) is an unofficial client for your own [Mealie](https://mealie.io) server.

- **No LimeBit Labs servers.** The app has no accounts, analytics or tracking of ours, and sends nothing to us.
- **Stored only on your phone.** Your server addresses, sign-in token, cached recipes, photos, shopping lists and
  preferences stay on the device. Sign-in data is kept encrypted. **Sign out** removes the saved data.
- **Direct communication only with your Mealie server.** Apart from update checks (below), the app talks only to the
  address(es) you enter, to sync recipes, lists and meal plans. Whoever runs that server controls the data stored there.
- **Update checks.** The app contacts `raw.githubusercontent.com` and `github.com` (downloads may be served from GitHub's
  own download hosts) solely to check for and download
  app updates (`version.json` and the APK). No Mealie server address, token or user data is ever sent in these
  requests. You can set the check frequency, or turn it off, in **Settings → About**; **Check now** always works.
- **Demo Mode** is offline: sample data is held in memory only, makes no Mealie requests and no automatic update checks (only a manual **Check now** contacts GitHub), and is discarded when you
  close the app or leave the demo.

**Contact:** open an issue at [GitHub Issues](https://github.com/LimeBit-Labs/YummySkillet/issues).
