# Specs — index

The specs of what this repository does: the spec answers *why*, the code answers *what*. Paths and method are those of
GuestFlow ([specs/README.md](https://github.com/adn-dev-adrien/guestFlow/blob/master/specs/README.md)); a spec cited but absent here is one of GuestFlow.
Paths `server/src/plugins/…` and `client/src/plugins/…` are where GuestFlow lays this repository.

## settings

- `google-calendar-oauth-rework` — Google Calendar via OAuth connect, calendar picker, per-reservation events kept in sync by hooks plus 15-minute reconcile. Code: `server/src/plugins/google-calendar/index.js`, `server/src/plugins/google-calendar/sync.js`, `server/src/plugins/google-calendar/oauthClient.js`.
