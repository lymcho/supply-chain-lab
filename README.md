# Supply Chain Lab

Interactive systems study: transportation, inventory, information and operational decisions.

Live site (GitHub Pages): https://lab.lingzhoudesign.com

- `index.html`: study landing page
- `flow-01.html`: The Cost of Waiting
- `flow-02.html`: The Value of Reliability
- `flow-03.html`: The Bullwhip Effect
- `flow-04.html`: The Price of Efficiency
- `flow-05.html`: The Geography of Inventory
- `flow-06.html`: The Value of Visibility
- `flow-07.html`: Local vs. Global Optimization
- `flow-01-v2.html`: life-cycle loop version, preserved
- `flow-01-v1.html`: original isometric experiment, preserved

Flow 01 is now the v3 network visualization (1 factory, 3 warehouses, 6 stores; per-lane lead time/variability, per-node cycle/safety stock, 3-warehouse vs 1-central-warehouse pooling comparison). The v2 life-cycle loop and v1 isometric versions are preserved as flow-01-v2.html and flow-01-v1.html. Flows 02–07 combine live analytical models with distinct interactive system views: arrival-time distributions and inventory buffers; upstream signal playback; a 40-day disruption replay; a schematic warehouse network and minimum-cost recommendation; an incident-response timeline; and direct comparison of transport-first, inventory-first, and system-optimal dispatch policies. All are educational models with explicit assumptions, not calibrated forecasts. `lab-scenes.js` and `lab-scenes.css` are shared, dependency-free visual components. No build dependencies. GitHub Pages publishes from main (root). Exact book citations pending access to the full text.
