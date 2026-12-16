# Almaty Marketplace Ops

Live demo: https://ferlinren.github.io/almaty-marketplace-ops/ (add `?present` for the guided tour)

A demo control center for a ride-hailing marketplace in Almaty, built with CARTO and deck.gl.

- **Every metric is synthetic**: orders, drivers, wait times, pickup distances, surge, trips and flagged zones.
  The railway bottleneck is an illustrative scenario.
- **Real geography**: district boundaries and railways come from Overture Maps (© OpenStreetMap contributors, ODbL).
  The basemap is © CARTO, © OpenStreetMap contributors.
- **Approvals stay in your browser**. Nothing is written to any server, and the marketplace API call is simulated:
  the app only shows the payload.
- The data is read live from the CARTO Data Warehouse with a read-only token limited to the app's own queries.

This repository holds only the built site.
