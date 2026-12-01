# Fixtures OnSAT — v0.9 Preview

This repository hosts an isolated preview of the compact match list and daily competition filters. It is separate from the stable application repository.

- Stable app: https://ahmedshehta1981.github.io/Fixtures-OnSAT/
- Preview app: https://ahmedshehta1981.github.io/-Fixtures-OnSAT-Preview/

The preview has its own entry page, JavaScript, manifest, and service worker. The stable app repository is not modified by this preview deployment.

The preview intentionally uses the same IndexedDB database name as the stable app so favorites, satellite selections, and hidden-channel pairs remain available on this browser. The daily competition filter is an additive, date-scoped preference.

Data source: https://fixturessat.blogspot.com/
