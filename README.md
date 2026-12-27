# PekStudios

Apps that tell you when the next episode or issue is out. This repository holds
no app code. It shows what the projects are and where to find them, and it has the
public pages of PekSeries.

| Project | What it is | Built with | Status |
|---|---|---|---|
| [PekSeries](https://github.com/AxmedStark/PekSeries) | Android app that tracks TV series | Kotlin, Jetpack Compose, Firebase | In development, not on Google Play yet |
| [PekComics](https://github.com/AxmedStark/PekComics) | Android app for reading comics and following new releases | Kotlin, Jetpack Compose | Just started, not on Google Play yet |
| [pek-platform](https://github.com/AxmedStark/pek-platform) | The code that the Android apps share | Kotlin, Gradle | Used by both apps |
| [PekSeries Telegram Bot](https://github.com/AxmedStark/PekSeries-Telegram-Bot) | New episode alerts in Telegram | Python, aiogram, PostgreSQL | First version |

## PekSeries

Follow your shows and get a notification when a new episode airs.

- **Home:** what is airing now, popular and upcoming, with filters by genre, type and year
- **Search:** find any show and see its rating, description and episodes
- **Watchlist:** your shows and their next episodes
- **Notifications:** a push when an episode airs, and a history where a tap opens the show
- **Profile:** how many series you follow, and how many episodes and hours that makes
- **Offline:** Home and the Watchlist open with the last saved data

You sign in with Google. The [architecture](https://github.com/AxmedStark/PekSeries/blob/main/ARCHITECTURE.md)
and the [changelog](https://github.com/AxmedStark/PekSeries/blob/main/CHANGELOG.md)
are in its repository.

What happens with your data: [privacy policy](https://axmedstark.github.io/PekStudios/pekseries/privacy/)
and [how to delete your account](https://axmedstark.github.io/PekStudios/pekseries/delete-account/).

## PekComics

The same idea for comics: read them, and know when a new one is out. The app has
just started: so far it opens and shows its name. A reader for the comics you
already have on your phone comes first, following new releases comes later. It uses
`pek-platform`, so it has the same design and checks as PekSeries.

Every change is in its [changelog](https://github.com/AxmedStark/PekComics/blob/main/CHANGELOG.md).

## pek-platform

Everything the Android apps have in common, in one place:

- the theme, buttons, cards, loading and error views
- the internet code, with cache, time limit and retry
- the build setup and the list of library versions
- the checks that run on every pull request

Each app links to one exact version of it. A change here reaches an app only
when that app moves its link, so an update can never break an app by surprise.

```mermaid
graph LR
    platform["pek-platform"] --> series["PekSeries"]
    platform --> comics["PekComics"]
```

## PekSeries Telegram Bot

For those who prefer Telegram to an app. Send it the name of a show or a TVMaze
link. It checks for new episodes every 15 minutes and sends you a message with
the poster and a short description.

| Command | What it does |
|---|---|
| `/add` | Add a series |
| `/list` | Show your series, and remove one |
| `/calendar` | Show when the next episodes air |
| `/help` | Explain how it works |

The bot and the app are separate: each has its own list of shows.

## Where the data comes from

Show and episode data comes from [TVMaze](https://www.tvmaze.com) and
[TMDB](https://www.themoviedb.org). These projects use the TMDB API but are not
endorsed or certified by TMDB.

## License

All rights reserved. The code of PekSeries, PekComics and their shared parts is
public to read, not to reuse: see [LICENSE](LICENSE). The Telegram bot has its
own license in its repository.
