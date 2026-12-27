# daily-apps

Three small web apps for everyday life, made for private family use.

| App | For | Language | Folder |
|---|---|---|---|
| One thing at a time | Adults | English | `adult/` |
| Eén ding tegelijk | Children of about 9 | Dutch (Flanders) | `kids/` |
| Samen spelen | Two children choosing a game and rules together, about 6 to 10 | Dutch (Flanders) | `samen/` |

## Put it online (once)
1. In this repository: Settings, then Pages.
2. Under "Build and deployment", Source: "Deploy from a branch".
3. Branch `main`, folder `/ (root)`, Save.
4. Wait a few minutes, then open the links below.

## Install on a phone
Open the app's own page, not the page that shows all apps:
- Adult: https://bridapps.github.io/daily-apps/adult/
- Kids: https://bridapps.github.io/daily-apps/kids/
- Playing together: https://bridapps.github.io/daily-apps/samen/

**Android, in Chrome**
1. Open the link.
2. Tap the three dots at the top right.
3. Tap "Add to Home screen", then "Install".

**iPhone or iPad, in Safari**
1. Open the link.
2. Tap Share. On iOS 26: tap the three dots first, then Share.
3. Scroll down and tap "Add to Home Screen".
4. Leave "Open as Web App" on and tap "Add".

**Then**
1. Open the app from its new icon while online, so it can save its offline copy.
2. Only now fill things in.
3. Kids' app: tap the gear icon and set it up together.

**If it does not work**
- 404 page: Pages is off or still starting. Wait and reload.
- No "Add to Home screen": the link probably opened inside WhatsApp or another app. Open it in Chrome or Safari.
- To remove an app, first copy the backup text, because removing it can erase its data.

## Data
- Everything typed stays in that browser. There is no account, server, sync or tracking.
- Fonts load from Google Fonts when online.
- Clearing browser data erases everything. Use the backup text in the app: adult, Senses; kids, gear icon.
- Never put real names or backup text in this repository: it is public.

## Change something
There is no build step. Edit `index.html` in the app's folder and commit to `main`. Phones get the new version the next time they open the app online.

- `index.html`: the whole app (markup, style, code)
- `sw.js`: offline copy. If you add files, list them here and raise the cache number.
- `manifest.webmanifest`, `icon-*.png`: name and icon on the home screen
- Saved data uses the browser keys `unacosa.v1` (adult) and `eending.kids.v1` (kids) and `samen.kids.v1` (playing together). Renaming them loses what people saved.

## Limits
- Not a treatment, and not tested in a study.
- No sound or alarm when the app is closed.
- Phone numbers in the adult app (112, 101, 106, 02 648 40 14) are for Belgium. Check them now and then. The two children's apps show no phone numbers, on purpose.
- Tested in a simulated phone browser, not on every real phone.

## Evidence
Each app lists its sources, with a strength rating and limits: adult, "Why it works this way"; kids and playing together, gear icon. The ratings are Claude's reading of abstracts and excerpts, not the authors' judgement. The design choices without a study behind them are marked there or in the limits.

## Licences
Icons in both children's apps: [Lucide](https://lucide.dev) 0.460.0, ISC, see `LUCIDE-LICENSE.txt` in their folders. The apps were written with Claude. No licence has been chosen for the rest.
