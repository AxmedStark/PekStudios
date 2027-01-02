# PekStudios

Android apps for the things you follow, collect and keep track of: series, comics,
books, movies, races and more. This repository holds no app code. It shows what the
projects are and where to find them, and it has the public pages of PekSeries.

| Project | What it is | Built with | Status |
|---|---|---|---|
| [PekSeries](https://github.com/AxmedStark/PekSeries) | Android app that tracks TV series | Kotlin, Jetpack Compose, Firebase | In a closed test on Google Play |
| [PekComics](https://github.com/AxmedStark/PekComics) | Android app for reading comics | Kotlin, Jetpack Compose, Firebase | In development, the reader works |
| [PekBooks](https://github.com/AxmedStark/PekBooks) | Android app for finding and reading books | Kotlin, Jetpack Compose | In development, the reader and the book search work |
| [PekMovies](https://github.com/AxmedStark/PekMovies) | Android app for digital movie releases and picking tonight's movie | Kotlin, Jetpack Compose | Just started |
| [PekShelf](https://github.com/AxmedStark/PekShelf) | Android app for collections, such as building sets, scale models and figures | Kotlin, Jetpack Compose | Just started |
| [PekLab](https://github.com/AxmedStark/PekLab) | Android app for electronic parts: stock, datasheets, projects and calculators | Kotlin, Jetpack Compose | Just started |
| [PekApex](https://github.com/AxmedStark/PekApex) | Android app for racing calendars, results and countdowns | Kotlin, Jetpack Compose | Just started |
| [PekSubs](https://github.com/AxmedStark/PekSubs) | Private Android app for subscriptions and regular payments | Kotlin, Jetpack Compose | Just started |
| [PekRadar](https://github.com/AxmedStark/PekRadar) | Android app with quiet notifications about events in the night sky | Kotlin, Jetpack Compose | Just started |
| [pek-platform](https://github.com/AxmedStark/pek-platform) | The code that the Android apps share | Kotlin, Gradle | Used by all the apps |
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

Read the comics you already have on your phone.

- **My comics:** choose your folder once, and see the covers and how far you have read
- **Files:** opens CBZ, CBR and PDF, also straight from a browser or a file app
- **Reader:** zoom, right to left for manga, and one long strip for webtoons
- **Free comics:** download episodes of Pepper&Carrot and read them without the internet

Following new releases comes later. The development version already has the sign-in
with Google, a profile page, and the screens to search and follow comics, still with
made-up ones. Every change is in its
[changelog](https://github.com/AxmedStark/PekComics/blob/main/CHANGELOG.md).

## PekBooks

Read the books you already have on your phone and look up new ones, without an account.

- **My books:** choose your folder once, and see the covers and how far you have read
- **Files:** opens EPUB, FB2, TXT and PDF, also straight from a browser or a file app
- **Reader:** text size, font, colors and margins, and every book opens where you stopped
- **Bookmarks and search:** mark a page, and find words inside a book (not in PDF yet)
- **Find books:** search by title, author or ISBN, and see what a book is about and its editions

Lists of what you want to read, are reading and have finished come next. Every
change is in its [changelog](https://github.com/AxmedStark/PekBooks/blob/main/CHANGELOG.md).

## The new apps

These six have just started. Their build, design and checks are ready, and the
first features are being written. This is what they are going to be:

- **PekMovies:** tells you when a movie comes out digitally, and helps you pick one for tonight
- **PekShelf:** a list of everything you collect
- **PekLab:** which electronic parts you have, and where they are
- **PekApex:** when the next race is, and how the last one ended
- **PekSubs:** what you pay for regularly, and when the next payment is due
- **PekRadar:** a quiet note when there is something in the sky to see with your own eyes

## pek-platform

Everything the Android apps have in common, in one place:

- the theme, buttons, cards, loading and error views
- the internet code, with cache, time limit and retry
- the sign-in with Google and the notifications
- the code for files: folders, zips, the pages of a PDF and zoom
- the build setup and the list of library versions
- the checks that run on every pull request

Each app links to one exact version of it. A change here reaches an app only
when that app moves its link, so an update can never break an app by surprise.

```mermaid
graph LR
    platform["pek-platform"] --> series["PekSeries"]
    platform --> comics["PekComics"]
    platform --> movies["PekMovies"]
    platform --> books["PekBooks"]
    platform --> shelf["PekShelf"]
    platform --> lab["PekLab"]
    platform --> apex["PekApex"]
    platform --> subs["PekSubs"]
    platform --> radar["PekRadar"]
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

The bot and PekSeries are separate: each has its own list of shows.

## Where the data comes from

Show and episode data in PekSeries comes from [TVMaze](https://www.tvmaze.com) and
[TMDB](https://www.themoviedb.org). These projects use the TMDB API but are not
endorsed or certified by TMDB.

The book search in PekBooks uses [Open Library](https://openlibrary.org).

The free comics in PekComics are [Pepper&Carrot](https://www.peppercarrot.com) by
David Revoy, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## License

All rights reserved. The code of the Android apps and their shared parts is
public to read, not to reuse: see [LICENSE](LICENSE). The Telegram bot has its
own license in its repository.
