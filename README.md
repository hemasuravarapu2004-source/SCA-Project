# Service-Oriented Distribution Network Model (MILP)

Interactive model for Supply Chain Analytics Project 2 (DataCo dataset, 62,897 cleaned orders).
Everything is in `index.html`: the cleaned-data inputs, the solver and the interface. There is no build step and no server.

## Deploy on GitHub Pages
1. Create a new public repository on GitHub, e.g. `service-network-milp`.
2. Upload `index.html` (and this README) to the root of the repository: **Add file → Upload files → Commit**.
3. Go to **Settings → Pages**. Under *Build and deployment*, set Source = **Deploy from a branch**, Branch = **main**, Folder = **/ (root)**, then Save.
4. After about a minute the site is live at `https://<your-username>.github.io/service-network-milp/`.

## How the model solves
- Binary hub decisions y_f: all 31 non-empty combinations of the 5 hubs are enumerated (combinations without enough capacity are skipped).
- For each combination, the shipment linear program (x_{f,m,k}) is solved exactly with a two-phase simplex.
- The cheapest feasible combination is the MILP optimum. Results match `service_network_milp.py` (SciPy HiGHS) to the dollar.

## Changing default inputs in code
Inside the second `<script>` block of `index.html`:
- `FAC`: hubs, capacities, fixed costs
- `LANE`: Standard Class lane cost per order
- `MULT`: shipping-mode cost multipliers
- `PRESETS`: scenario presets
- `DATA`: demand and late fractions from the cleaned order table (`mm` = market, mode, orders, late orders, ...)
