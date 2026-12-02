# rss-feeds

Feeds built from the public upload lists of YouTube channels, published at
https://chargingthefuture.github.io/rss-feeds/ for a feed reader to subscribe to.

Read [DISCLAIMER.md](DISCLAIMER.md) first. It says what a listing here does and does not mean, and
it is the same text the site's front page shows.

## What is here

| Path | What |
|---|---|
| `channels/<slug>.json` | A channel's collected upload list: id, title, date, and whether the date is approximate. Committed, because it cannot be rebuilt on demand. May carry a `cutoff` and a `titleFilter`, both applied when the feed is built. |
| `scripts/collect-youtube-archive.ts` | Reads a channel's upload list with yt-dlp (metadata only, no video, no API key) and merges it into the archive. |
| `scripts/update-readme.ts` | Rewrites the channel list below from `channels/`. |
| `scripts/build-youtube-feeds.ts` | Renders one RSS feed per archive into `dist/youtube/<slug>.xml`, the site's index page, and the watch page's lists into `dist/watch/data/`. |
| `reader/index.html` | The watch page, https://chargingthefuture.github.io/rss-feeds/watch/ — the channels marked for it (`watch` not `false`), 50 videos a page, a Watched button, a Watched list, Saved, a form to add any feed, and Remove from my list. Copied to `dist/watch/` by the build. |
| `dist/read/` | The shared copy, https://chargingthefuture.github.io/rss-feeds/read/ — the same file with no sign-in. It starts with the Skills Economy blog, demo videos (`avenhood`) and recorded broadcasts instead of the owner's channels. Lists stay in the browser; a warning says to download a backup to keep them. Written by the build. |
| `.github/workflows/collect.yml` | Adds, refreshes or removes a channel, or refreshes all of them, rewrites the README's channel list, and opens a pull request with what changed. Merging it starts the deploy. |
| `.github/workflows/deploy.yml` | Builds `dist/` and publishes it to GitHub Pages. |

## Channels

<!-- channels:start -->
71 channels. Written from `channels/` by `pnpm readme`; do not edit by hand.

| Slug | Channel | Feed cut before | On /watch/ | Feed |
|---|---|---|---|---|
| `avenhood` | https://www.youtube.com/@Avenhood | none | yes | https://chargingthefuture.github.io/rss-feeds/youtube/avenhood.xml |
| `berrics` | https://www.youtube.com/@berrics | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/berrics.xml |
| `brightsideofficial` | https://www.youtube.com/@BRIGHTSIDEOFFICIAL | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/brightsideofficial.xml |
| `carolinegirvan` | https://youtube.com/@carolinegirvan | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/carolinegirvan.xml |
| `christitustechnical` | https://youtube.com/@ChrisTitusTechnical | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/christitustechnical.xml |
| `clipchampcom` | https://www.youtube.com/@clipchampcom | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/clipchampcom.xml |
| `colbertlateshow` | https://www.youtube.com/@ColbertLateShow | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/colbertlateshow.xml |
| `dannoskill` | https://www.youtube.com/@dannoskill | 2026-11-29 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/dannoskill.xml |
| `doctorly` | https://www.youtube.com/@Doctorly | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/doctorly.xml |
| `donttellcomedy` | https://www.youtube.com/@DontTellComedy | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/donttellcomedy.xml |
| `driver61` | https://www.youtube.com/@Driver61 | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/driver61.xml |
| `drmattdrmike` | https://www.youtube.com/@DrMattDrMike | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/drmattdrmike.xml |
| `dustinnickerson` | https://www.youtube.com/@DustinNickerson | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/dustinnickerson.xml |
| `eamonandbec` | https://www.youtube.com/@eamonandbec | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/eamonandbec.xml |
| `epicurious` | https://www.youtube.com/@epicurious | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/epicurious.xml |
| `ericarhodescomedy` | https://www.youtube.com/@ericarhodescomedy | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/ericarhodescomedy.xml |
| `expeditionevans` | https://www.youtube.com/@ExpeditionEvans | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/expeditionevans.xml |
| `f1reverse` | https://www.youtube.com/@f1reverse | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/f1reverse.xml |
| `filmcrux` | https://www.youtube.com/@FILMCRUX | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/filmcrux.xml |
| `flashgitz` | https://www.youtube.com/@Flashgitz | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/flashgitz.xml |
| `formula1` | https://www.youtube.com/@formula1 | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/formula1.xml |
| `formulaaddict` | https://www.youtube.com/@formulaaddict | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/formulaaddict.xml |
| `garmin` | https://www.youtube.com/@Garmin | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/garmin.xml |
| `garminretailtraining` | https://www.youtube.com/@GarminRetailTraining | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/garminretailtraining.xml |
| `gonewiththewynns` | https://www.youtube.com/@gonewiththewynns | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/gonewiththewynns.xml |
| `growwithjo` | https://www.youtube.com/@growwithjo | 2023-12-31 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/growwithjo.xml |
| `howcast` | https://www.youtube.com/@howcast | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/howcast.xml |
| `howtocooksmarter` | https://www.youtube.com/@HowToCookSmarter | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/howtocooksmarter.xml |
| `jeremyethier` | https://www.youtube.com/@JeremyEthier | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/jeremyethier.xml |
| `joey-helms` | https://www.youtube.com/@Joey_Helms | 2026-11-29 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/joey-helms.xml |
| `jumpropedudes` | https://www.youtube.com/@JumpRopeDudes | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/jumpropedudes.xml |
| `karaandnate` | https://www.youtube.com/@KaraandNate | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/karaandnate.xml |
| `lastweektonight` | https://www.youtube.com/@LastWeekTonight | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/lastweektonight.xml |
| `learnonlinevideo` | https://www.youtube.com/@LearnOnlineVideo | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/learnonlinevideo.xml |
| `leticiabufoni` | https://www.youtube.com/leticiabufoni | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/leticiabufoni.xml |
| `markbone` | https://www.youtube.com/@markbone | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/markbone.xml |
| `mercedesamgf1` | https://www.youtube.com/@MercedesAMGF1 | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/mercedesamgf1.xml |
| `michael-girdley` | https://www.youtube.com/@Michael-Girdley | 2026-11-26 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/michael-girdley.xml |
| `morganjay` | https://www.youtube.com/@morganjay | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/morganjay.xml |
| `mrpaulxavier` | https://www.youtube.com/@MrPaulXavier | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/mrpaulxavier.xml |
| `neoexplains` | https://www.youtube.com/@neoexplains | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/neoexplains.xml |
| `netflixisajoke` | https://www.youtube.com/@netflixisajoke | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/netflixisajoke.xml |
| `nicolasgrant` | https://www.youtube.com/@NicolasGrant | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/nicolasgrant.xml |
| `nicorosberg` | https://www.youtube.com/@NicoRosberg | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/nicorosberg.xml |
| `nitrocross` | https://www.youtube.com/@nitrocross | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/nitrocross.xml |
| `nutritionmadesimple` | https://www.youtube.com/@NutritionMadeSimple | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/nutritionmadesimple.xml |
| `parlayrevival` | https://www.youtube.com/@ParlayRevival | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/parlayrevival.xml |
| `petecorrealeofficial` | https://www.youtube.com/@petecorrealeofficial | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/petecorrealeofficial.xml |
| `realcandaceo` | https://www.youtube.com/@RealCandaceO | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/realcandaceo.xml |
| `realtime` | https://www.youtube.com/@RealTime | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/realtime.xml |
| `redbull` | https://www.youtube.com/@redbull | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/redbull.xml |
| `redbullbike` | https://www.youtube.com/@RedBullBike | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/redbullbike.xml |
| `redbullmotorsports` | https://www.youtube.com/@RedBullMotorsports | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/redbullmotorsports.xml |
| `redbullracing` | https://www.youtube.com/@redbullracing | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/redbullracing.xml |
| `redbullskateboarding` | https://www.youtube.com/@RedBullSkateboarding | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/redbullskateboarding.xml |
| `sailinglavagabonde` | https://www.youtube.com/@SailingLaVagabonde | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/sailinglavagabonde.xml |
| `sailinguma` | https://www.youtube.com/@SailingUma | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/sailinguma.xml |
| `sailingzatara` | https://www.youtube.com/@SailingZatara | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/sailingzatara.xml |
| `sebastiancomedy` | https://www.youtube.com/@sebastiancomedy | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/sebastiancomedy.xml |
| `storyblocks` | https://www.youtube.com/@Storyblocks | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/storyblocks.xml |
| `svdelos` | https://www.youtube.com/@svdelos | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/svdelos.xml |
| `thedailyshow` | https://www.youtube.com/@TheDailyShow | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/thedailyshow.xml |
| `theodd1sout` | https://www.youtube.com/@TheOdd1sOut | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/theodd1sout.xml |
| `therealmarksmalls` | https://www.youtube.com/@therealmarksmalls | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/therealmarksmalls.xml |
| `tilscience` | https://www.youtube.com/@tilscience | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/tilscience.xml |
| `tomorrowsfilmmakers` | https://www.youtube.com/@TomorrowsFilmmakers | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/tomorrowsfilmmakers.xml |
| `vox` | https://www.youtube.com/@Vox | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/vox.xml |
| `wearetherace` | https://www.youtube.com/@WeAreTheRace | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/wearetherace.xml |
| `wildlingsailing` | https://www.youtube.com/@WildlingSailing | 2024-10-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/wildlingsailing.xml |
| `wired` | https://www.youtube.com/@WIRED | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/wired.xml |
| `zachnoetowers` | https://www.youtube.com/@ZachNoeTowers | 2024-09-01 | yes | https://chargingthefuture.github.io/rss-feeds/youtube/zachnoetowers.xml |
<!-- channels:end -->

## Adding or removing a channel

Actions → "Add or remove a channel" → Run workflow. Give the channel as `@handle` or a full address.

- **add** (the default) collects the channel. The cutoff box starts filled with `2024-09-01`: the
  archive still collects everything, but the feed stops there — videos dated on or after the date
  are never written into it. Change the date, or clear the box for no cutoff. The date is kept on
  later refreshes; run again with the channel and a new date to change it.
- **remove** deletes the channel's archive, so its feed comes off the site once merged. Use the same
  handle it was added with. Git history keeps the file.

Leave the channel box empty with **add** to refresh every channel already collected; each keeps its
own cutoff.

A run that changes something rewrites the channel list above and opens a pull request with both; the change goes live once that is
merged. The run's summary prints each feed's address. Subscribe to it in a reader.

## The watch page

https://chargingthefuture.github.io/rss-feeds/watch/ reads the same lists the feeds carry, with no
feed reader in between.

- Channels A to Z, each with how many videos are not yet marked watched.
- A channel's videos 50 to a page, newest or oldest first, with the page number in the address.
- A title opens the video in the browser; Play here plays it on the page.
- Nothing is marked watched until Watched is pressed. The video then leaves the list, with Undo.
- A channel reopens at the video last opened, or the page last viewed.
- What is watched is kept in that browser. Signing in, at the foot of the channel list, also saves
  it to `watched.json` in a private GitHub repository of the reader's own, through a fine-grained
  access token limited to that repository (Contents, read and write). The sign-in form takes the
  repository as the username and the token as the password, so the browser's password manager
  saves and fills them; they are never put in an address, so they are not in the browser's
  history. Every device reads the same file, picks up changes when the page comes back into view,
  and sends its own a few seconds after each press.
- ☆ Save on any video keeps it under Saved videos, at the top of the channel list, whether or not
  it is marked watched. Saved videos travel with the watched list when signed in.
- Back up or restore copies the list out as text and pastes it back.

## Dates

Without an API key, an upload date comes from a relative label on the channel page ("2 years ago")
and is approximate, so an entry near a cutoff can fall on the wrong side. Every such entry is
marked, the feed's description says so, and an existing date is never overwritten by a later
approximate one. Leave a margin around a date that matters.

## Locally

```
pnpm install
pnpm collect -- --channel @SomeChannel --cutoff 2024-12-31   # needs yt-dlp on PATH
pnpm build                                                     # writes dist/
pnpm readme                                                    # rewrites the channel list in this file
pnpm typecheck
```
