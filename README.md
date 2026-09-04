# Scoot

Scoot maps every e-scooter that someone in East Lakeview reported as badly parked, using Chicago 311 complaints going back to 2022. It is for anyone who has squeezed past a scooter dumped across the sidewalk and wondered whether it is just their block.

Live at [scoot.caseymhudetz.workers.dev](https://scoot.caseymhudetz.workers.dev). Part of [Lakeview Labs](https://lakeview-labs.caseymhudetz.workers.dev).

## How it works
Single standalone `public/index.html`, no backend. It calls the Chicago Data Portal directly from the browser and keeps the response in `localStorage` for six hours, so a second visit draws instantly. Deployed to Cloudflare Workers as static assets. Every push to `main` deploys automatically.

## What you can do with it
Press play and the map steps through every month since June 2022, keeping a faint trail of everything already reported, so you can watch the centre of the problem drift. The map runs full width and owns every touch that lands on it, so pinch, one finger drag and double tap all work. Scroll the page from above or below it. A soft density wash sits under the dots, dropping back to a ghost when you pick a single month so a thin scatter still has something to sit against. Tapping any month on the timeline filters the map to it.

## About the map
There is no map library and no tiles. The basemap is inline SVG, and the street positions were measured from the coordinates the city attaches to these very complaints. Clark Street is a least squares fit through 129 complaint addresses on Clark, which is why the diagonal lands where it does.

## Notes on the data
Chicago publishes no general noise or nuisance complaints, so this uses `E-Scooter Parking Complaint` from the 311 service request dataset, filtered to Ward 44. That is about 1,200 records since June 2022. The month notes next to the timeline say what else was happening in the neighborhood. They are context, not a claim about cause.

The findings under "things you would not guess" are recomputed from the data on every load rather than written out by hand, so they stay true as the city adds records instead of quietly going stale.
