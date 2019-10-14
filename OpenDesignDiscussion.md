Some design notes:

1) Prefer an API response that includes most of the current puzzle state (instead of recreating from numerous smaller calls)

2) Have a WebSocket stream to the FE that can pass realtime-ish updates to state (player selected square, clues entered / changed / etc.)

Ideal PUZ workflow:

1) Someone uploads .puz
2) .puz is decrypted into Objects
3) puzzle is persisted in data store
4) Instance of solvable puzzle is initiated by user
5) Puzzle + solve info available
6) Solvers work to solve, solve data is persisted.
