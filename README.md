# daily-apps

Two small web apps for everyday life, made for private family use.

| App | For | Language | Folder |
|---|---|---|---|
| One thing at a time | Adults with ADHD and sensory sensitivities | English | `adult/` |
| Eén ding tegelijk | Children of about 9 | Dutch (Flanders) | `kids/` |

## Install on a phone
Open the app's page, then:
- Android, Chrome: menu, "Add to Home screen" or "Install".
- iPhone, Safari: Share, "Add to Home Screen".

Add the icon first, then fill things in.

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
- Saved data uses the browser keys `unacosa.v1` (adult) and `eending.kids.v1` (kids). Renaming them loses what people saved.

## Limits
- Not a treatment, and not tested in a study.
- No sound or alarm when the app is closed.
- Phone numbers shown (112, 101, 102, 106, 02 648 40 14) are for Belgium. Check them now and then.
- Tested in a simulated phone browser, not on every real phone.

## Evidence
Each app lists its sources, with a strength rating and limits: adult, "Why it works this way"; kids, gear icon. The ratings are Claude's reading of abstracts and excerpts, not the authors' judgement. The design choices without a study behind them are marked there or in the limits.

## Licences
Kids' icons: [Lucide](https://lucide.dev) 0.460.0, ISC, see `kids/LUCIDE-LICENSE.txt`. The apps were written with Claude. No licence has been chosen for the rest.
