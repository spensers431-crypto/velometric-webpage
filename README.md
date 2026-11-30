# VeloMetric

**Ride safer. Know your ride.**

VeloMetric is a small sensor pod for your bike. It spots hard stops, rough roads and falls, and alerts someone if you crash. It measures lean, braking and road bumps 100 times a second, and the VeloMetric Ride app for iPhone turns that into a ride you can read.

![VeloMetric product website](docs/screenshots/hero.png)

## The product website

### Two ways to ride: Everyday and Performance

One switch changes the whole site. **Everyday** keeps it simple for commuters, and **Performance** shows every number for racers. Light and dark themes are a separate switch.

![Performance mode in the dark theme, replaying a sample ride](docs/screenshots/hero-dark-performance.png)

### What it tracks

Speed, braking, lean angle, crash alerts, road roughness and a smoothness score after every ride. Every event is time-stamped and pinned to the map.

![Six things it notices for you](docs/screenshots/tracks.png)

### A sample ride, decoded

An interactive 8.5-minute city ride, fall included. Visitors can switch between lean, speed, braking and bump charts, follow the route on the map, and jump to any event.

![Interactive sample ride summary](docs/screenshots/sample-ride.png)

### Every ride rates the road

Ride stats from all riders, pooled anonymously, give each street a score, so riders can pick the smoothest, safest way.

![Route ratings](docs/screenshots/routes.png)

### On a phone

<img src="docs/screenshots/mobile.png" alt="VeloMetric website on a phone" width="320">

## Ride pages in this repo

This repo holds the pages that show real rides from the app:

| Page | File | Who it's for |
|---|---|---|
| **VeloMetric Rides** | `public/index.html` | Anyone with the link. A table of every ride: date, distance, time, top speed, max lean and hard brakes. GPS routes are never shown. |
| **VeloMetric Studio** | `public/studio.html` | The VeloMetric team. Sign-in required, and only Supabase admins can see rides. Shows weekly distance, every ride's stats, and a map with lean and speed charts for each ride. |

Live at https://moonlit-peony-787959.netlify.app (Studio at `/studio.html`).

### How the data flows

```
Pod ──Bluetooth──▶ iPhone app ──saves each ride──▶ Supabase (database + built-in web API)
                                                          │
                       Rides page ◀──ride summaries───────┤   public, stats only
                       Studio     ◀──full rides───────────┘   admins only, after sign-in
```

- The iOS app writes rides straight to the `rides` table in Supabase. There's no separate server.
- The Rides page reads the `ride_summaries` view, which has stats only, with no GPS points or events.
- Studio signs in with Supabase Auth. Row-level security only returns full rides to accounts in the `admins` table.
- Both pages are plain HTML, CSS and JavaScript, with no build step.

### Run and deploy

Open `public/index.html` in a browser; it reads the same live data as the real site.

The site is hosted on Netlify (project `moonlit-peony-787959`) and isn't connected to this repo yet, so deploys are manual:

```sh
netlify deploy --dir public          # private preview link, live site untouched
netlify deploy --prod --dir public   # publish to the live site
```

To deploy on every push instead, connect this repo in Netlify (Site configuration → Build & deploy → Link repository). Use publish directory `public` and leave the build command empty.

### Security notes

- The Supabase key in the pages is the project's **publishable** key, which is meant to be public. What it can do is limited by the database's security rules.
- Those rules currently let **anyone** add a ride, with no sign-in, and they make every ride summary public. That's fine for testing, but should be tightened before real users' rides are stored.
