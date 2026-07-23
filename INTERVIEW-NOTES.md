# Defending this project in an interview

Not part of the application. A crib sheet for talking about it.

---

## What changed from the version in your prep material

Only two things:

1. **The frontend is plain JavaScript, not React.** Same routes, same
   role-aware navigation, same flows, same client-side routing — the router is
   just written by hand against the History API instead of using React Router.
2. **Secrets moved to `.env`.** The MongoDB URI, JWT secret and Gmail app
   password are read from environment variables instead of being written in the
   source.

Everything else your Q&A bank and script cover is unchanged: shared `hms`
database, port 80, the same five services, the same seven auth endpoints,
cache-aside Redis, Axios for inter-service calls, the same schemas.

---

## "Why no framework on the frontend?"

This will get asked. The honest answer is the strong one:

> "The interesting problems in this project are on the backend — service
> boundaries, caching, authorisation, what happens when a service is down. A
> framework would have added a build step and a runtime I would then have to
> reason about on top of all that. With plain DOM and `fetch` there is nothing
> between me and the browser, so I can account for every line. If this grew
> past eight screens or needed shared client state, I would reach for a
> framework — at this size it would have been weight without benefit."

If they push on what you lose: no component reuse and no reactive rendering —
every table is redrawn by hand, and there is no virtual DOM diffing it, so a
large list would repaint more than it needs to. Say that plainly. Knowing the
trade-off is the point.

**"You wrote your own router — walk me through it."** Have this ready:

> "Three pieces. A click listener on the document catches any link marked
> `data-link`, calls `preventDefault` so the browser does not navigate, and
> hands the path to the router. The router calls `history.pushState` to change
> the URL, finds the matching route, and renders that view into the page.
> Second, a `popstate` listener, because pushState does not fire on Back — the
> browser changes the URL and I have to re-render for it. Third, Nginx returns
> `index.html` for any unmatched path, so a refresh or a pasted link on
> /patients still boots the app and the router picks it up from
> `location.pathname`."

The detail worth volunteering: the sidebar is only rebuilt when entering the
app, not on every navigation — that is what makes it feel like an SPA rather
than a page swap.

There are also route guards on top: a route declares which roles may open it,
and the router redirects anyone else. They are convenience, not security —
every API call is authorised again on the server.

---

## The five questions most likely to come up

**"Where is authorisation actually enforced?"**
On the server, on every protected route. `authenticate` verifies the JWT
signature and attaches the user; `authorize('admin', 'receptionist')` checks the
role and returns 403. The frontend hides links the user cannot use, but that is
cosmetic — anyone can skip the UI and call the API with Postman, which is
exactly why the check has to live in the service.

**"Why does each service verify the token instead of asking the auth service?"**
Because the token is stateless. It is signed with a shared secret, so any
service holding that secret can verify it locally — no network call, no shared
session store. The cost is that a token cannot be revoked before it expires,
which is why expiry is short and refresh tokens are on the list.

**"Explain the caching."**
Cache-aside on the patient service. Read: check Redis, return on a hit; on a
miss query MongoDB, write the result back, return it. Write: delete the key so
the next read repopulates. Patients are read far more often than they are
written — doctors, reception and billing all pull up the same records — which
is the ratio where this pays off.

**"What happens when something it depends on goes down?"**
Two different answers, both worth giving. Redis going down is survivable: the
cache calls are wrapped, so reads fall through to MongoDB. The patient service
going down is not survivable for booking — the appointment service returns 503
telling the user to try again, and the 3-second timeout stops a slow neighbour
from piling up requests here. A circuit breaker would be the next step.

**"What is the weakest part?"**
Pick the synchronous coupling and mean it: booking blocks on two HTTP calls, so
those services must be up at that moment. Timeouts limit the damage but do not
remove the coupling. The fix is a message broker for anything that does not need
an immediate answer, plus a circuit breaker for what does.

The shared database is the honest second answer — see below.

---

## Have an answer ready for

**"You said each service owns its data, but they share one database."**
This one is worth pre-empting rather than being caught by:

> "They share the `hms` database, yes — that is a simplification I made to keep
> the setup manageable. Each service only ever touches its own collections and
> never queries another's, so the code boundary holds. But the pattern is not
> fully enforced: nothing stops a service from reading someone else's
> collection, and a schema change can ripple. Proper database-per-service is
> the fix, with events to share what needs sharing."

**"Why microservices for something this size?"**
> "For the architecture itself. A monolith would genuinely have been simpler —
> one deployment, one database, transactions that just work. I wanted to hit the
> problems this pattern creates: service boundaries, consistency across
> services, what happens when one is down. That is the whole reason for the
> shape."

**"What would you do next?"**
Database-per-service. Async messaging for inter-service calls. Refresh tokens
with a Redis denylist. Hash the OTPs at rest and rate-limit the endpoints. An
automated test suite and a CI pipeline. Kubernetes once any of that needs to
scale.

**"What did you find hardest?"**
Inter-service communication inside Docker — services cannot reach each other on
`localhost`, they need Docker's DNS service names. And Nginx path rewriting: the
trailing slash in `proxy_pass` decides whether the location prefix is stripped
or the full path passes through, which took some debugging.

A good specific one, if they want detail: the app route `/patients` and the API
path `/patients/` differ by one character, and Nginx automatically 301s the
slashless form of a proxied location — so visiting `/patients` was redirecting
to the API and dumping JSON in the browser. The fix was an exact-match
`location = /patients` block, since exact matches take priority over prefix
matches. That is the kind of thing you only find by testing every route.

---

## Demo you can run live

The patient service sets an `X-Cache` header, so the caching claim on your
resume can be shown rather than asserted:

```bash
curl -s -D - -o /dev/null -w "\ntime: %{time_total}s\n" \
  -H "Authorization: <your token>" http://localhost/patients/
```

First call returns `X-Cache: MISS`, the second `X-Cache: HIT`. Note the
difference in time — that is the number to quote when someone asks "how much
faster?"
