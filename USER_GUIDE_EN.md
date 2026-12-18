# YummySkillet user guide

[По-русски](USER_GUIDE_RU.md) · [Back to README](README.md)

YummySkillet shows the recipes of your self-hosted [Mealie](https://mealie.io) server on your phone and keeps a copy
there, so you can read, search, shop and cook without a connection. Pictures use made-up sample recipes.

## Contents

1. [Install and update](#1-install-and-update)
2. [Connect to a Mealie server](#2-connect-to-a-mealie-server)
3. [Demo Mode](#3-demo-mode)
4. [Browse and search](#4-browse-and-search)
5. [Cooking mode and timers](#5-cooking-mode-and-timers)
6. [Meal Planner](#6-meal-planner)
7. [Shopping lists](#7-shopping-lists)
8. [Offline sync and the Outbox](#8-offline-sync-and-the-outbox)
9. [Developer options](#9-developer-options)
10. [If something goes wrong](#10-if-something-goes-wrong)

## 1. Install and update

You need Android 8.0 or later. Download `YummySkillet-v<version>-release.apk` from the
[Releases page](https://github.com/LimeBit-Labs/YummySkillet/releases) and open it. If Android asks, allow your browser
or file manager to install unknown apps.

**To update**, download the newer APK from Releases and install it over the old app. Do not uninstall first: that would
remove the saved recipes and any changes not yet sent. The installed version is shown in **Settings → About**.

## 2. Connect to a Mealie server

<img src="images/en/sign-in.png" width="300" alt="Sign-in screen">

The app has no built-in address. On the sign-in screen:

1. **Primary (LAN) URL**: your server, for example `https://mealie.example.com` or `http://nas.local:9000`.
2. **Secondary URL** (optional): a second address for the same server (VPN or HTTPS) used when the first does not answer.
3. Press **Test connection**. A version number means the server answered.
4. Enter your Mealie user name and password, or switch on **Use a long-lived API token** and paste a token made in your
   Mealie profile.
5. Press **Sign in**. The first download of recipes starts.

Plain `http://` is accepted only for local addresses (single-word host names, `.lan`, `.local`, `.home.arpa`, private
IP ranges, Tailscale). Everything else needs `https://`. Away from home use a VPN or HTTPS: over plain HTTP another
device on a foreign network could capture your password.

If the phone has a fingerprint, face or screen lock, the app asks for it on start and after five minutes in the
background (switch it in **Settings → Security**).

## 3. Demo Mode

Press **Try Demo Mode** under the sign-in form to look around with sample recipes and shopping lists, no
server needed. Nothing is saved: the demo disappears when the app closes or when you press **Settings → Set Up Real
Server**. Importing from a link and the camera are not available in the demo.

## 4. Browse and search

<img src="images/en/recipes.png" width="300" alt="Recipe list"> <img src="images/en/recipes-dark.png" width="300" alt="Recipe list, dark theme">

- **Search** by name, description, ingredient, category or tag. Several words must all match; `ё` and `е` are the same.
- **Ingredients only** searches just ingredient lines: `курица рис` finds recipes with both.
- **Chips** filter by favorites, category and tag. The **sliders** button sorts (A–Z, recent, favorites first, random).
- **Surprise Me** opens a random recipe from the current list.
- **Pull down** to fetch changes now. The heart marks a favorite (saved to your Mealie user).
- Press **+** to create a recipe or **Import from URL**. You can also share a link from your browser to YummySkillet.

Open a recipe to see description, ingredients, steps and notes. Tick ingredients and steps as you go; use **Add to list**
to put ingredients on a shopping list. The menu (three dots) has **Edit recipe**, **Export and print** and **Delete
recipe**. Photos are added, changed or removed only in the editor, and take effect on **Save**.

## 5. Cooking mode and timers

<img src="images/en/cooking.png" width="300" alt="One step with a timer">

- **Cooking Mode** on a recipe enlarges the text and keeps the screen on (can be turned off in Settings).
- **Start cooking** shows one step per screen with **Previous**, **Next** and **Finish**.
- A step that names a time ("35 минут", "25 min") gets a round timer: tap it, or use **Start**, **Pause**, **+1 min**,
  **Reset**.
- Timers keep running when you leave the recipe, close the app or lock the phone, and several can run at once. When one
  ends a notification shows the recipe and step; tap it to open that step.
- On Android 13+ allow notifications the first time you start a timer. On Android 12 timers need **Alarms & reminders**.
  A battery saver can still delay them, so for anything you must not burn, also watch the phone.

## 6. Meal Planner

Open **Meal plan** from the navigation. The **Week** tab shows seven days with Breakfast, Lunch, Dinner and Side slots.

- Use the arrows or **Today** to change week.
- Press **Add a meal on …** on a day, choose the meal and either search for a recipe or type a note such as "Leftovers".
- From a recipe, **Plan meal** picks a date and meal for it.
- Remove an entry with its remove button.
- **Shop week** puts the ingredients of the whole week's recipes on a new shopping list named "Meal Plan: …".

The plan is the household's Mealie meal plan, so it needs the server to change it. The **Events** tab is described in
[Developer options](#9-developer-options).

## 7. Shopping lists

<img src="images/en/shopping.png" width="300" alt="Shopping list">

The lists are your household's Mealie lists, cached on the phone for use in a shop with no signal.

- **New list** creates a list. **Add item** takes a name, optional quantity and unit.
- Tap or swipe an item to tick it; do the same to untick. **Remove checked** clears ticked items for everyone.
- The pencil edits an item, the bin deletes it. Pull down to refresh.
- **List actions** (menu on the list) has **Rename list** and **Delete list**. Deleting asks first and removes all items
  in the list. Renaming and deleting a list need a connection; offline, the app tells you the server is unreachable.
  If Mealie refuses, the app says so and the list stays as it was.

## 8. Offline sync and the Outbox

Reading, searching, cooking and shopping work from the copy on the phone. New and changed recipes, photos, deletions,
ticks and favorites are queued in the **Outbox** and sent when the server can be reached. A card marked **Waiting to
sync** has a change not yet sent.

The app syncs when opened and every few hours in the background. The cloud icon at the top shows the state (synced,
syncing, offline, failed). Tap it to see the last sync, how many changes wait, and **Sync now**.

In **Settings → Mealie Server & Sync**, **Full Resync** downloads everything again, and changes the server refused are
listed under **Refused by the server** with **Retry** and **Discard change**. **Download All Recipe Photos** saves
photos for offline use. Only what you changed is sent, so edits of different fields by different people are both kept.
Signing out removes saved data and drops unsent changes; the app tells you how many first.

## 9. Developer options

Some features are not part of Mealie itself. They live in a hidden menu so they stay off unless you want them.

**To unlock:** open **Settings** and tap the app version in **About** seven times quickly. A message counts the last
taps, then says **Developer options unlocked**; the **Developer options** button appears in Settings. Inside:

- **Meals for Events** (off by default): menus for dinner parties or barbecues with guests, notes, courses and servings,
  and **Add all to shopping list**. Events are stored only on this phone and are not synced with Mealie.
- **Multi-word unit local fallback** (on by default): reads amounts such as "ст. л." when Mealie's parser drops them.
- **Hide Developer options** removes the button again.

## 10. If something goes wrong

| What you see | What to do |
|---|---|
| Server unreachable | Check the Wi-Fi or VPN and the address in Settings. |
| Plain HTTP works only on the local network | Use `https://` for that address. |
| Your session has expired | Sign out and sign in again (unsent changes are dropped). |
| Recipe comes back with "Permission denied" | Only its owner or an admin can delete it. |
| Banner: changes were refused | Tap it; **Retry** or **Discard change**. A name already taken is the usual reason. |
| A recipe stays "Waiting to sync" | The server cannot be reached; it is sent again by itself. |
