# My Football
> Track the major football leagues

My Football helps you follow the major European football leagues.
It shows live league **standings**, **fixtures** (recent results and upcoming
matches grouped by matchweek), and per-team **schedules**. Adding a
[TheSportsDB](https://www.thesportsdb.com/) API key in Settings unlocks the
premium tier, which adds a **Live scores** tab (with phone alerts when a goal
is scored while that tab is open), **Player stats** leaderboards
(top scorers, assists & cards, with player drill-down from each row), and
richer team data.

## Screenshots

<a href="screenshots/table.jpeg"><img src="screenshots/table.jpeg" alt="League standings screenshot" width="19%"></a>
<a href="screenshots/matches.jpeg"><img src="screenshots/matches.jpeg" alt="Fixtures screenshot" width="19%"></a>
<a href="screenshots/scorers.jpeg"><img src="screenshots/scorers.jpeg" alt="Top scorers screenshot" width="19%"></a>
<a href="screenshots/assists.jpeg"><img src="screenshots/assists.jpeg" alt="Top assists screenshot" width="19%"></a>
<a href="screenshots/cards.jpeg"><img src="screenshots/cards.jpeg" alt="Cards leaderboard screenshot" width="19%"></a>

<a href="screenshots/live-score.jpeg"><img src="screenshots/live-score.jpeg" alt="Live score screenshot" width="19%"></a>
<a href="screenshots/live-scorers.jpeg"><img src="screenshots/live-scorers.jpeg" alt="Live scorers screenshot" width="19%"></a>
<a href="screenshots/config.jpeg"><img src="screenshots/config.jpeg" alt="Config screenshot" width="19%"></a>
<a href="screenshots/player_info.jpeg"><img src="screenshots/player_info.jpeg" alt="Player info screenshot" width="19%"></a>
<a href="screenshots/lineup.jpeg"><img src="screenshots/lineup.jpeg" alt="Lineup screenshot" width="19%"></a>

## Using the app

### Choose a league and season

- Tap `League` above the screen to choose a followed league.
- Tap `Season` to choose the season to display.
- Open `Settings` to change followed leagues. Choose a country, then select or clear leagues.
- Keep at least one league selected.

### Move between screens

- Tap `Table` to view league standings.
- Tap `Matches` to view results and upcoming fixtures.
- Tap `News` to see headlines for the selected league.
- If you have a Premium key, tap `Stats` or `Live` to open those screens.
- Tap the settings icon in the top-right corner to open `Settings`.

### Table

- Tap a team row to open that team's details and schedule.
- With a Premium key, double-tap a team row to open the team's latest line-up.
- Pull down on the table to refresh the standings.

### Matches and team schedules

- Tap `Results` or `Upcoming` to switch between finished matches and future fixtures.
- Tap a matchweek heading to expand or collapse its fixtures.
- In `Results`, tap a finished match to view its goal details.
- Double-tap a finished match to view its line-up.
- In `Upcoming`, double-tap a future match to set a kick-off reminder.
- Long press a future match to see a predicted result: the estimated home
  win, draw and away win chances, a verdict, and the reasons behind them.
- The verdict comes with a 1/X/2 tip: `1` home win, `X` draw, `2` away win.
  A slight favourite gets `1X` or `X2`, and a match that is too close to
  call gets `1X2` (see [also](http://stryktipset.kruskakli.se/)).
- The prediction is an estimate based on the league table (points per game,
  goal difference), home advantage and recent form. Recent form is measured
  against the strength of each opponent: a loss to a top side counts less
  than a loss to a bottom side. It is not betting advice.
- With a free API key, recent form can be incomplete; the sheet says when
  data is missing instead of guessing.
- A single tap on an upcoming match does not open it.
- A reminder is available only before kick-off for a match that is not postponed.
- Choose `Off`, `15 min`, `30 min`, `60 min`, or `120 min` before kick-off.
- Tap `Save` to schedule the reminder. Choose `Off` and save to cancel it.
- For a new reminder, `15 min` is selected by default.
- Allow notifications when prompted. Without permission, reminders stay silent until you enable notifications in system settings.
- If a reminder stays silent after you saved it, check Settings → Apps → my_football → Notifications. Both the main notifications switch and the 'Match reminders' category must be on; the app cannot re-enable a category you turned off there.
- The app uses inexact alarms, so no exact-alarm permission is needed, and Doze may delay delivery by minutes.
- On a team's details page, tap a finished match for goal details.
- Double-tap a finished match to view its line-up.
- Double-tap an eligible upcoming match to set a reminder.
- Long press a future match to see a predicted result and the reasons for it.
- Pull down on a match list or team schedule to refresh it.

<a href="screenshots/match-prediction.jpeg"><img src="screenshots/match-prediction.jpeg" alt="Match predictionscreenshot" width="19%"></a>

### Match recaps

- Tap a finished match to open its details. The recap sits at the top, above
  the goal list.
- On supported Android phones, Gemini Nano (the model built into the phone)
  writes a short recap in prose. Tap `Show recap` to read it. It is labelled
  "Written by on-device AI". Nothing is sent to a server.
- If the on-device model is unavailable, too slow, or its text does not match
  the match facts, tap `Show facts` instead to see the plain facts: the final
  score and, with a Premium key, the goals and cards.
- The on-device AI needs a supported phone. As of 28 October 2026, Google lists
  these for Gemini Nano direct model access (the feature this app uses):
  - **Google:** Pixel 9, 10 and 11 series (including the Pro, Pro XL and Pro Fold models).
  - **Samsung:** Galaxy S26 series, Galaxy Z Fold7, Z Fold8, Z Flip8 and Z TriFold.
  - **Other brands:** a range of Xiaomi, OnePlus, OPPO, vivo, Honor, Motorola,
    POCO, realme, Sony and Sharp models.
  - Older phones, such as the Pixel 8 and Galaxy S24, are not on the list.
    Phones with an unlocked bootloader are not supported.
  - The list changes over time. See the **Device support** section of
    [Google's ML Kit GenAI page](https://developers.google.com/ml-kit/genai).
- The app does not download the Gemini Nano model itself. If the model is not
  yet on your phone, only `Show facts` is available.

<a href="screenshots/ai-recap.jpeg"><img src="screenshots/ai-recap.jpeg" alt="AI recap screenshot" width="19%"></a>

### News

<a href="screenshots/news-flash.jpeg"><img src="screenshots/news-flash.jpeg" alt="News Flash screenshot" width="19%"></a>

- Add your own free GNews API key in `Settings` to use the News tab. News is
  available to Free and Premium users.
- Pull down on News to fetch current headlines for the selected league. Opening
  the tab does not make a network request; saved headlines are shown first.
- Tap a headline to expand its description, then tap the article button to open
  the source in the in-app browser.
- Set the headline age limit to 1, 3, or 7 days in `Settings` → `News max age`.
  The default is 1 day.

### Stats and Live

- In `Stats`, tap `Scorers`, `Assists`, or `Cards` to choose a leaderboard.
- Tap a player row to open that player's details. Player details need a Premium key.
- In a match line-up, tap the team selector to switch between the two teams.
- Tap a player row to open details when they are available.
- In `Live`, tap a match to view its goal details. Scores refresh while this screen is open.
- The first time you open `Live`, allow notifications to receive goal alerts while this screen is open.
- Pull down on `Stats` or `Live` to refresh its data.

### Settings

- To add a Premium key, enter it in `Settings` and tap `Save`.
- Tap `Validate key` to test the key.
- Tap the eye icon to show or hide the key.
- Tap `Use free key` to remove the saved key.
- Add and validate your own GNews key in `Settings` to enable News.
- Set `News max age` in `Settings` to 1, 3, or 7 days (default: 1 day).
- To follow a league, choose its country in `Settings`, then tap its checkbox.
- Tap a selected checkbox to unfollow that league. Keep at least one league selected.

## Download & install (Android)

Prebuilt Android APKs are published on the repository's
[**Releases**](../../releases) page. They require Android 8.0 (API 26) or
newer.

1. Open the latest release and download **`app-release.apk`** (the universal
   build that works on any device). Advanced users can instead pick the smaller
   ABI-specific APK matching their phone (`arm64-v8a`, `armeabi-v7a`, or
   `x86_64`).
2. On the phone, allow **Install unknown apps** for your browser or file
   manager when prompted.
3. Open the downloaded APK and confirm installation.
4. Launch the app. To enable the premium features, open **Settings** and paste a
   TheSportsDB API key (see *Free vs. premium* below).

At startup, the app checks for a newer version at most once every 24 hours.
If one is available, tap `Update now` to open its release page, or tap `Later`
to close the prompt. If the app cannot reach GitHub, no prompt appears.
Locally built (development) versions report `dev` and never check for
updates.

> **iPhone:** direct APK downloads are not available. For iOS source-build
> instructions, see [DEVELOPERS.md](DEVELOPERS.md).

## Free vs. premium

The Free key just gives you a small sample data set, just to give you an
idea of how it looks like. You'll need a Premium key to have any real
use/joy of the App (Note: the App is not sponsored or have anything to
do with the `thesportsdb.com` apart from enabling the display of the data
obtained from them).

The app stores your key securely on this device.

## For developers

For setup, project layout, tests, device runs, and releases, see [DEVELOPERS.md](DEVELOPERS.md).

## License

[MPL-2.0](LICENSE).
