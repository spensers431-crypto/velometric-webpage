# VeloMetric web pages

The website for **VeloMetric**, a ride-tracking app. Rides recorded in the VeloMetric iOS app show up here a few seconds after the rider taps **Finish**.

**Live site:** https://moonlit-peony-787959.netlify.app

![VeloMetric Rides, light mode](docs/screenshots/rides-light.png)

## Pages

| Page | File | Who it's for |
|---|---|---|
| **VeloMetric Rides** (`/`) | `public/index.html` | Anyone with the link. A table of every ride: date, distance, time, top speed, max lean and hard brakes. GPS routes are never shown. |
| **VeloMetric Studio** (`/studio.html`) | `public/studio.html` | The VeloMetric team. Sign-in required, and only accounts listed as admins in Supabase can see rides. Shows weekly distance, every ride's stats, and a map with lean and speed charts for each ride. |

### Dark mode

Both pages follow the device's light or dark setting.

![VeloMetric Rides, dark mode](docs/screenshots/rides-dark.png)

### On a phone

<img src="docs/screenshots/rides-mobile.png" alt="VeloMetric Rides on a phone" width="320">

### Studio sign-in

![VeloMetric Studio sign-in](docs/screenshots/studio-sign-in.png)

## How it works

```
iPhone app ──saves each ride──▶  Supabase (database + built-in web API)
                                        │
Rides page  ◀──ride summaries───────────┤   public key, stats only
Studio      ◀──full rides───────────────┘   admins only, after sign-in
```

- **There's no server of our own.** The iOS app writes rides straight to the `rides` table in Supabase, using Supabase's built-in web API.
- **The Rides page** reads the `ride_summaries` view: stats only, with no GPS points or events.
- **Studio** signs in with Supabase Auth. Supabase's row-level security only returns full rides to accounts in the `admins` table.
- Both pages are plain HTML, CSS and JavaScript, with no build step.

## Run it locally

Open `public/index.html` in a browser. It reads the same live data as the real site.

## Deploy

The site is hosted on Netlify (project `moonlit-peony-787959`). It isn't connected to this repo yet, so deploys are manual. From the project folder:

```sh
netlify deploy --dir public          # private preview link, live site untouched
netlify deploy --prod --dir public   # publish to the live site
```

To deploy on every push instead, connect this repo in Netlify (Site configuration → Build & deploy → Link repository). Use publish directory `public` and leave the build command empty.

## Notes

- The Supabase key in the pages is the project's **publishable** key, which is meant to be public. What anyone can do with it is limited by the database's security rules.
- Those rules currently let **anyone** add a ride to `rides`, with no sign-in, and they make every ride summary public. That's fine for testing, but should be tightened before real users' rides are stored.
