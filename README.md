# Secret Spot Map — San Antonio

A free, mobile-friendly local discovery guide for San Antonio.

## Included
- Search and category filters
- Address-verified locations with official source links
- Directions links
- Interactive Leaflet map; a pin is geocoded when a visitor selects “Show on map”
- Responsive desktop and mobile layout
- No paid API key and no transit data

## Publish free with GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then click **Save**.
4. Wait for GitHub Pages to publish. The live URL will appear in the Pages section.

## Data quality
Only records marked **Address Verified** with an official source URL and a specific visitor address are included in this initial public dataset. Candidate and Needs Review records are excluded. Address verification does not guarantee entrance-level GPS accuracy, current hours, or public access. Pins are geocoded only when a visitor selects “Show on map”; map tiles and geocoding are provided by OpenStreetMap services.

## Updating the guide
Edit the `PLACES` array in `index.html`. Keep source URLs and verification notes current. Do not publish private contact details, API keys, or unverified records.

## Attribution
Map data © OpenStreetMap contributors. Map library: Leaflet.
