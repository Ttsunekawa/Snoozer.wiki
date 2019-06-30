# Frontend Routes
Our components are organized as follows:

- `Root`
   - `App`
     - `NavBar`
     - (main component goes here)

The following routes, defined in `App`, will render components under `NavBar`.

- `/`
  - `Splash`
- `/login`
  - `SessionForm`
- `/signup`
  - `SessionForm`
- `/leagues/:id/match`
  - `TeamIndex`
    - `TeamIndexItem`

`Note: This will render the 2 teams playing each other that week`

- `/leagues/:id/team`
  - `TeamIndexItem`
- `/leagues/:id/standings`
  - `TeamIndex`
    - `TeamIndexItem`
- `/leagues/:id/settings`
  - `LeagueForm`

