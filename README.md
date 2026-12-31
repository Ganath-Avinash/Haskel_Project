# Haskell and SQLite trial

A first try at using a database from Haskell. The program opens `test.db`, creates a `users` table, adds one row and prints all rows. It uses the `sqlite-simple` library.

```bash
cabal run
```

The code is in [`app/Main.hs`](app/Main.hs). My larger Haskell project is [TransportSense](https://github.com/Ganath-Avinash/Traffic_Emission_Haskell).

Made by [Ganath Avinash](https://github.com/Ganath-Avinash).
