# Privacy Policy

Last updated: 2026-12-23

Certy Music is an independent, unofficial Windows desktop app that wraps YouTube Music. This policy explains what data the app handles and where it goes.

## Summary

- The app itself has no analytics, telemetry, or crash reporting, and the developer runs no server that receives your data.
- Your Google login session is handled by YouTube Music and Google, and is stored only on your PC.
- Some features send limited information to third parties (Discord, GitHub, and the bundled Better Lyrics extension's lyrics services). Details are below.
- If you choose to send a bug report, feature request, or other inquiry through the Google Form, the developer receives what you submit.

## Data stored on your PC

The following data is stored on your PC in the app's data folder (`%APPDATA%`) and is not sent to the developer. Some of it, such as identifiers and tokens, is sent to the services described below.

- **Login session (cookies).** Created when you sign in to Google/YouTube Music. In packaged builds the cookie store is encrypted with Windows DPAPI, which protects it from other Windows accounts and from copying the files to another PC, but not from software running under your own Windows account. See "Security Warning" in the [README](README.md).
- **App settings.** Shortcut keys, window size and position, language, update channel, auto-update, Discord on/off, whether Discord activity is hidden while paused, and what the close button does.
- **Better Lyrics settings.** Stored in the bundled extension's local storage.
- **Identifiers and caches.** A random ID used for update checks, a key and access token created by Better Lyrics, and YouTube Music's cache and site data.

Uninstalling deletes the app's data folder for the current Windows account. Data for other Windows accounts and downloaded installers in `%LOCALAPPDATA%\certy-music-updater` may remain.

## Data sent to third parties

### Google / YouTube

The app loads `music.youtube.com` and uses Google sign-in. Your listening, account, and device data is handled by Google under [Google's Privacy Policy](https://policies.google.com/privacy).

To build the album link shown in Discord Rich Presence, the app asks YouTube Music (from inside its own page) for the album's playlist ID. This request goes to YouTube only, and the result is kept in memory while the app runs.

### Discord Rich Presence

When Discord Rich Presence is on (it is on by default; you can turn it off in the app's settings tab), the app passes the following to your local Discord client:

- the track title, artist, and album
- the album art URL
- links to the song, artist, and album pages on music.youtube.com (so people viewing your profile can click through)
- whether playback is paused, and playback timestamps while playing

You can also choose to hide the activity while paused (off by default). The app then clears the activity when playback pauses and sends it again when playback resumes.

Discord then shows this on your Discord profile, which other people may see depending on your Discord privacy settings. The app does not send this data to any server of its own. Discord's handling is covered by [Discord's Privacy Policy](https://discord.com/privacy).

### Updates (GitHub)

The app checks GitHub Releases for new versions (shortly after start and every 6 hours) and downloads installers from there. GitHub receives the usual connection information, such as your IP address, and a random ID stored on your PC. Checks run even when auto-update is off. This is covered by [GitHub's Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

### Feedback and inquiries (Google Forms)

The app's settings tab has a link to a [feedback form](https://forms.gle/MU6j6R96dxfBBwrZA) hosted on Google Forms, used for bug reports, feature requests, and other inquiries. Clicking it opens the form in your default browser. The app does not fill in or attach anything.

The form does not require you to sign in and does not collect your email address automatically. Only the "other inquiry" section asks for it: you can type an email address there if you want a reply. It is optional, but without it the developer cannot reply to you. The address is used only to reply to your inquiry. The developer deletes it, including the form response and any reply emails in the developer's mailbox, within 30 days after the inquiry is resolved.

In bug reports and feature requests, you can optionally include links, for example to a screenshot or video. The developer can open that link and see whatever it shows, so check it for personal information first. The linked file is hosted by the service you chose, under that service's own privacy practices.

Nothing is sent unless you submit the form. If you do, your answers, including any link or email address, are sent to Google and the developer can read them. They are used to investigate and fix problems, consider feature requests, and handle inquiries. Do not include passwords or other sensitive information. Google's handling is covered by [Google's Privacy Policy](https://policies.google.com/privacy).

### Better Lyrics extension (third-party services)

The app bundles the [Better Lyrics](https://github.com/better-lyrics/better-lyrics) extension to show synced lyrics. The extension contacts third-party services, which include:

- Better Lyrics services (`betterlyrics.org`, including its Unison lyrics service and mirrors)
- `lyrics.api.dacubeking.com`, which may also contact Cloudflare for a bot check
- Google Translate (`translate.googleapis.com`), when you turn on translation or romanization
- Google Fonts and Fontshare, to load fonts
- GitHub and `themes.betterlyrics.org`, when you use themes

Lyrics requests can include the video ID, title, artist, duration, album and ISRC (a recording code). Results from other sources such as LRCLIB may come through these services. Unison requests include a persistent ID generated by the extension. If you turn on translation or romanization, lyric text and the video ID are sent to Unison, and lyric text may also be sent to Google Translate. If you submit lyrics, vote, report or set a nickname in Unison, that is sent too. Each service has its own privacy practices, which the developer of Certy Music does not control. Turning off lyrics sources, or not opening the lyrics tab, does not stop all requests. The app currently has no setting to disable the extension.

## What the developer collects

The app sends no data to the developer by itself. The developer receives only what you choose to send, such as a feedback form response (see "Feedback and inquiries" above) or a GitHub issue. The developer can also see the aggregate download statistics that GitHub shows for releases.

## Children

The app is not directed at children. Use of YouTube Music is subject to Google's age requirements.

## Changes

If this policy changes, the new version will be published in this repository with an updated date.

## Contact

Open an issue at <https://github.com/ddoiy13/certy-music/issues>. GitHub issues are public, so do not include personal information.
