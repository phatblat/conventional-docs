# Backlog just module

The skill ships `backlog.just` and `backlog.py` beside `SKILL.md`: a `just` module that lists open items by priority (`just backlog` or `just backlog list <priority>`) and files a new one (`just backlog new "<title>" [priority]`). To adopt it in a repository whose justfile you control:

1. Copy `backlog.py` to `scripts/backlog.py` and `backlog.just` to `.config/just/backlog.just`. The module's `set working-directory := '../..'` assumes that location (repo root two levels up); adjust it if you place the file elsewhere.
2. Import it from the project's `justfile` as a module, not with `import`, so its recipes live under the `backlog` namespace:

   ```just
   # Lists open backlog items by priority and files new ones
   [group('backlog')]
   mod backlog '.config/just/backlog.just'

   alias bl := backlog
   ```

The `bl` alias belongs in the importing justfile: an alias inside the module can only target the module's own recipes and cannot see the module's name.
