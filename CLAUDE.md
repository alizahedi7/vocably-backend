## Commit conventions

All commits MUST follow [Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/#specification).

### Message format

```
<type>[optional scope][!]: <description>

[optional body]

[optional footer(s)]
```

- **type**: one of
  - `feat` — a new feature (correlates with MINOR in SemVer)
  - `fix` — a bug fix (correlates with PATCH in SemVer)
  - `docs` — documentation-only changes
  - `refactor` — code change that neither fixes a bug nor adds a feature
  - `perf` — performance improvement
  - `test` — adding or correcting tests
  - `build` — build system or dependencies (pyproject.toml, Dockerfile, docker-compose.yml, Makefile)
  - `ci` — CI configuration
  - `chore` — maintenance that touches no app code or tests (e.g. .gitignore, .env.example)
  - `style` — formatting only, no logic change
- **scope** (optional, recommended): the area of the codebase in parentheses, e.g. `feat(auth):`, `fix(api):`, `refactor(models):`, `test(words):`, `build(docker):`. Use short, consistent, lowercase scopes matching module/package names under `app/` (e.g. `auth`, `api`, `models`, `schemas`, `services`, `db`, `alembic`).
- **description**: imperative mood, lowercase, no trailing period, ≤ 72 chars (e.g. "add JWT refresh endpoint", not "Added JWT refresh endpoint.").
- **body** (optional): explain *what* and *why*, not *how*. Separate from the description with a blank line.
- **breaking changes**: append `!` after the type/scope (`feat(api)!: ...`) and/or add a `BREAKING CHANGE: <description>` footer. Either MUST be present for any backward-incompatible change (correlates with MAJOR in SemVer).
- **footers**: `<token>: <value>` format, e.g. `Refs: #123`, `Reviewed-by: ...`.

### Examples

```
feat(words): add spaced-repetition scheduling to review queue
```

```
fix(auth): reject expired refresh tokens in /auth/refresh

Tokens past their expiry were still accepted because the check
compared against issued-at instead of expires-at.

Refs: #42
```

```
feat(api)!: rename /v1/cards endpoints to /v1/words

BREAKING CHANGE: all /v1/cards routes are removed; clients must
migrate to /v1/words.
```

```
build(docker): pin postgres image to 16-alpine
```

```
test(services): cover duplicate-word handling in WordService
```

### Splitting changes into commits (atomic commits)

- **One logical change per commit.** Never bundle unrelated changes into a single commit. If the description needs "and" to connect unrelated things, split it.
- **Group related files together.** A logical change spans all files it requires: e.g. a new endpoint plus its schema, service function, and tests belong in ONE commit; but that endpoint and an unrelated bug fix belong in TWO commits.
- **Migrations travel with their model change**: an alembic migration commits together with the model change that required it.
- **Tests go with the code they test** when written in the same change; standalone test improvements are their own `test:` commit.
- **Formatting/refactoring is separated from behavior changes**: never mix a `refactor`/`style` change with a `feat`/`fix` in the same commit.
- Before committing, review the full working tree (`git status`, `git diff`), plan the sequence of commits, and stage selectively (`git add <paths>` or `git add -p`) so each commit is self-contained, buildable, and reflects exactly one logical change.
- Each commit should leave the project in a working state (tests passing, imports resolving).

## Admin surface

The read-only admin analytics API backing the standalone **vocably-admin** dashboard.

- **Role**: `users.is_admin` (boolean, defaults false). Grant/revoke out of band —
  `make grant-admin who="+989121234567"` (add `revoke=1` to remove). There is no
  self-service path to admin and no endpoint that escalates a user.
- **Gate**: every `/api/v1/admin/*` route depends on `CurrentAdmin` (`require_admin` in
  [deps.py](app/api/deps.py)), which layers on `get_current_user`. Unauthenticated → **401**;
  authenticated non-admin → **403** (the token is valid, the user just lacks access).
  Gating is per-route by design — a new admin route MUST take `CurrentAdmin`, or it is public
  to any signed-in user.
- **Endpoints**: `overview`, `registrations?days=1..365`, `auth-methods`, `users`,
  `categories`, `words`. All GET, all platform-wide, none mutate — with one
  deliberate exception: `PATCH /admin/decks/{id}/publish` curates Explore.
  Publishing is admin-only because there is no report path and no moderation
  queue; an open publish button without one is an unreviewed-content problem
  rather than a feature. Opening it to deck owners later is a permission
  change, not a migration. That one route publishes *and* unpublishes, and
  `GET /admin/builds/{id}` reports where the built deck currently stands as
  `deckIsPublic` — see "Publishing is still a separate, deliberate act".
  Books are the same act for the library: `POST /admin/books/ingest` queues an
  ingest, `GET /admin/books` and `GET /admin/books/{id}` are the review, and
  `PATCH /admin/books/{id}/publish` curates — see "The reader".
- **Response contract**: schemas in [admin.py](app/api/v1/schemas/admin.py) serialise via
  `serialization_alias` to **camelCase** to match vocably-admin's TypeScript types. Renaming a
  field is a breaking change for that client — keep the aliases in sync with the dashboard.
- **Layering** follows the rest of the app: router → `AdminService` → `AdminRepository` port →
  `SqlAlchemyAdminRepository`. Aggregates are computed in SQL, not by loading rows into Python.
- `users.last_login_at` is stamped on every OTP and Google sign-in (`AuthService`); it powers
  the "Last Login" column and the active-users metric. `NULL` means never signed in since the
  column was added.

## One account, two ways in

A phone and an email can sit on one account, whichever it was created with.
`POST /auth/link/request-otp` sends a code to the new one, `POST
/auth/link/verify-otp` attaches it, `DELETE /auth/link/{email|phone}` takes one
off. All three need a session and answer the account as it now stands; tokens
are never reissued, because the user id is the one thing linking cannot change.

- **`auth_method` is history, never policy.** It records how the account was
  *created* and feeds the admin breakdown. An account made by phone may hold an
  email and a Google identity too. Branching on it to decide how someone may
  sign in is the bug.
- **A way in is a phone or a Google identity. A verified email alone is not
  one.** There is no email-code sign-in: an email signs in *through Google*, so
  until Google has actually signed in with it (`google_sub` is set) nothing can.
  That is the whole lockout rule — the phone comes off only while `google_sub`
  remains, the email only while `phone` does — and it is why a phone account
  that links a non-Google address can never remove its phone. Counting the
  verified email as a way in would let that account lock itself out for good.
- **Only a *proven* email is unique.** `uq_users_verified_email` is a partial
  index over `is_email_verified`. `users.email` used to be whatever a Google
  token said, checked by nobody; unique across every row would let an address
  somebody merely claimed block its real owner from linking it. The predicate
  is what makes `identifier_already_in_use` mean "another account verified it".
- **There is no `is_phone_verified` column, and that is deliberate.**
  `users.phone` is only ever written after a texted code, so the flag would
  always equal `phone IS NOT NULL` — a column that can only be wrong, and one
  every seed, script and fixture would have to remember to set. It is a derived
  property on `User` and on the wire (`UserOut.is_phone_verified`).
- **Google is believed about an email only where it is authoritative**: an
  `@gmail.com` address, or `email_verified` *with* `hd` (Workspace) — Google's
  own guidance. `email_verified` alone records a check made when the Google
  account was created, and a third-party mailbox may have changed hands since.
  `GoogleIdentity.email_verified` carries that judgement, not the raw claim.
- **Google sign-in finds an account by `sub`, then by verified email, then
  creates one.** The second step is what makes an email linked to a phone
  account open *that* account, and it rebinds `google_sub` even over an older
  one: the address is the credential, with the limits any email-based recovery
  has — the account follows the mailbox. An address Google cannot vouch for
  never finds anybody. An older account is marked verified the next time Google vouches for
  it, unless another account already proved the address — that one keeps it.
- **Changing the email keeps the Google identity; removing it does not.**
  Replacing an address must not remove a way in, or a Google-only account would
  lock itself out by changing to an address that is not a Google account.
  `DELETE /auth/link/email` clears `email`, the flag **and** `google_sub`:
  leaving the identity behind would let the Google account back in to an
  account whose owner had just removed it.
- **Unlinking is one guarded statement** (`unlink_phone` / `unlink_email`), the
  `bank_day` pattern. Removing the phone on one device and the email on another
  in the same second cannot both succeed. It belongs under "Writes that two
  requests can reach at once".
- **Linking codes live in Postgres, not Redis** — `account_link_challenges`,
  one row per `(user, kind)`, replaced on each request so it needs no sweeper.
  Consuming the code and writing the identifier are one transaction, which is
  the only way "invalidate the code and update the user atomically" is true;
  and Redis is never load-bearing in this codebase. It is a separate table from
  `otp_challenges` because that one signs in whoever holds a phone, while this
  one belongs to a signed-in user and is **bound to its target** — a code that
  proved one address cannot attach another.
- **The throttle runs before the "already in use" check, and that order is the
  control.** A 409 tells the caller that a phone or address has an account, so
  every question must cost a slot (one a minute, five an hour, per account and
  kind, through the shared Redis limiter). Checked the other way round the
  refusals are free and this is an account-enumeration oracle.
  `test_asking_whether_a_number_is_taken_costs_a_slot` fails if they are swapped.
- **A wrong linking code is 400 `invalid_otp`, never 401.** On a route that
  carries a bearer token a 401 reads as a dead session: a client refreshes,
  retries — a second attempt spent on the same wrong code — and signs the user
  out. `InvalidLinkCodeError` is therefore not an `AuthenticationError`, though
  it shares the sign-in code's `code`. The router commits on it, as
  `/auth/otp/verify` does, or the three-attempt cap never engages.
- **There is no merge.** An identifier another account verified is refused, and
  the copy says what does work: sign in to the other account and remove it, or
  delete that account. Merging two accounts means choosing between two streaks,
  two XP ledgers, two handles and two boxes for every shared card — none of it
  mechanical, all of it irreversible, and the obvious takeover vector.
- **[identifiers.py](app/domain/services/identifiers.py) is the only place a
  phone or email is normalised.** E.164 with separators and Persian/Arabic
  digits folded; email trimmed and lowercased, nothing cleverer. A unique index
  compares bytes, so a second normaliser is how one phone gets two accounts. A
  national number (`0912…`) is refused rather than completed.
- **Email is LetterMint's HTTP API** (`EMAIL_SENDER=lettermint`,
  `LETTERMINT_API_TOKEN`, `EMAIL_FROM` on a verified domain). In production the
  console sender is **refused at send time, not at startup** — unlike the
  guards in `config.py`, a missing mail provider must cost the one feature that
  needs it, not the deploy that introduced it. The email's wording is in
  [templates.py](app/infrastructure/email/templates.py); like the prompts, it
  is copy a learner reads.
- **The backfill is narrow** (migration `e5b7a2c94d18`): only `@gmail.com`
  addresses on Google accounts are marked verified, and only where no other row
  shares the address. Everything else waits for its next Google sign-in or a
  code. Marking them all would bless claims nobody checked.

`tests/api/test_account_linking.py` holds the flow, `test_auth_google.py` the
sign-in resolution, and `test_account_link_migration.py` runs the real
migration over production-shaped rows (Postgres only).

## AI surface

`POST /api/v1/ai/lookup` backs the "AI Card Magic" deck; `POST /api/v1/ai/story`
backs practice stories.

- **Provider** is chosen by `AI_PROVIDER`: `stub` (default — deterministic, offline,
  what the tests run against), `anthropic`, or one of the OpenAI-protocol gateways
  `avalai` / `gapgpt` / `tabitoken` / `agentrouter` / `gemini` (Google direct). Model, base URL, timeout, and max tokens are
  all env config ([config.py](app/core/config.py)) because the right model changes
  faster than this code does. `ANTHROPIC_BASE_URL` points the Anthropic adapter at
  any gateway speaking the Anthropic protocol.
- **One adapter drives every gateway.**
  [openai_compatible_ai_service.py](app/infrastructure/ai/openai_compatible_ai_service.py)
  holds every guardrail; [providers.py](app/infrastructure/ai/providers.py) is that
  class plus a name, a default URL and any header it gates on. A gateway-specific
  quirk goes in the subclass — never a fork of the transport, or the next
  schema-fallback fix lands in one of four places.
- **Both schema fallbacks are live, not theoretical.** A gateway can *reject*
  `response_format` with a 400 (`agentrouter` did, as a Claude proxy) or
  *accept it and answer off-schema* (`tabitoken` does). Those are precisely the
  two latches in `_request`/`_complete` — which is why neither may be removed
  as dead code.
- **`agentrouter` speaks the Responses API now, not Chat Completions.** Since
  2026-11 its catalogue is three GPT reasoning models (`gpt-5.6-sol`,
  `gpt-6-astra`, `gpt-6.1-sol`), every Claude name answers "no available
  channel", and those models refuse `/v1/chat/completions` outright. The
  subclass sets `uses_responses_api`, and `_responses_request` is the one other
  shape the transport has: same key, same guardrails, `reasoning.effort=low`
  because at the default effort a 6.x model spent its whole output budget
  thinking and returned nothing. `gpt-5.6-sol` answers in ~5 s with no
  reasoning tokens; the 6.x models take 20–40 s and ~500 reasoning tokens per
  card, so it is the build model to prefer there.
- **`default_headers` does not override the user-agent** in the `openai` SDK any
  more than in the Anthropic one; the SDK appends to its own. Both Claude proxies
  gate on an exact `claude-cli` string and answer `401 unauthorized client
  detected` without it, so headers go through `_forced_header_client`, an httpx
  request hook that gets the last word. Verified by measurement, not docs.
- **Give each gateway its own settings block.** Pointing `AVALAI_BASE_URL` at
  GapGPT works, and production ran that way for weeks, but the name then lies in
  the logs, in `ai_lookup_entries.provider` and on every lexicon sense. The old
  `avalai_ai_service` module survives only as an import shim for `benchmarks/`.
- **Never commit a key.** Every `*_API_KEY` is environment-only; startup fails if
  a gateway in the chain lacks its key or its `*_MODEL` — there is no sane default
  across an arbitrary gateway's model catalogue.
- **The prompt is the product surface.** [prompts.py](app/infrastructure/ai/prompts.py)
  decides tone, dictionary register, and age-appropriateness of everything a learner
  reads on a card. Review changes to it as a product change, not a refactor. Both
  providers share it and the response payload models in
  [payloads.py](app/infrastructure/ai/payloads.py).
- **Guardrails** live in the prompt + `LookupStatus`: a sentence is reduced to its key
  item (`extracted`), a typo corrected (`corrected`), native-language input translated
  (`translated`), and unintelligible input returns *no* senses (`unsupported`) rather
  than an invented definition. Learner text is always wrapped in `<learner_input>` and
  declared to be data, never instruction.
- **Never trust the model's shape.** Responses are schema-constrained (`output_config`
  for Anthropic, `response_format` for the OpenAI-protocol gateways), then
  re-validated with Pydantic; one retry, then `ExternalServiceError` → **502**.
  Gateways that reject the schema parameter fall back to prompt-enforced JSON
  automatically.

### Failover

`AI_FALLBACK_PROVIDERS` is an ordered, comma-separated list tried when
`AI_PROVIDER` fails.
[FailoverAIService](app/infrastructure/ai/failover_ai_service.py) is the whole
mechanism, and it exists because one gateway is one point of failure: a
seven-minute upstream stall on 2026-08-17 turned every lookup in that window into
a 502 with nothing to catch it.

- **It sits at the bottom of the chain**, inside `raw_ai_provider()` —
  `cache → lexicon → grounded → FAILOVER → [primary, fallback, …]`. Wrapped
  *outside* the cache, a fallback would route around the cache and the lexicon
  and re-buy the corpus at the moment the app can least afford it. Below them,
  one entry and one lexeme serve every learner whichever gateway wrote them.
  It is also why the enricher and translator get failover for free: both are
  handed `raw_ai_provider()` directly.
- **It delegates seven methods, not two** — the port's pair plus `translate_only`,
  `translate_senses` and `enrich_senses`, the structural protocols
  `GroundedAIService` and `LexiconAIService` cast it to, and the reader's
  `disambiguate_sense` and `translate_passage`. Miss one and that path loses
  failover at runtime with no type error to catch it.
- **It trips on `ExternalServiceError` and nothing else.** The adapters already
  funnel every transport error, status code, content filter and schema failure
  into that one type, so it means "this gateway did not answer". A
  `ValidationError` is about the learner's input and would fail identically
  everywhere — retrying it elsewhere spends money to produce the same 422.
- **All gateways exhausted → `AllProvidersUnavailableError`**, a *subclass* of
  `ExternalServiceError`. It carries its own `code` so a client can say something
  truer than "try again", and stays a subclass so the `isinstance` walk in
  `app.api.errors` still maps it to 502 and `_is_provider_failure` still halts a
  deck build — which becomes more correct, since it now means the whole fleet is
  down rather than one gateway having a bad minute.
- **The budget is bounded.** `AI_FAILOVER_DEADLINE_SECONDS` (45) caps the whole
  call, and a gateway whose own timeout will not fit in what remains is skipped
  *before* it is started. The first gateway is always tried, however small the
  deadline: answering a misconfiguration by making zero calls would turn a slow
  lookup into a total outage. The SDK's transport retries dropped from 2 to 1
  for the same reason — a second gateway beats a third attempt at a stalled one.
- **The circuit breaker is never load-bearing**, exactly like `SingleFlight`.
  In-process, unsynchronised, so the API and each worker hold their own view and
  two requests can both slip through half-open; both cost one redundant call.
  Correctness is the try-the-next-one loop, which works with every breaker
  permanently closed.
- **A single-gateway chain is not wrapped** — one provider behind a failover loop
  is the same provider plus a layer of logs.
- **`LookupResult.provider`/`.model` say who actually answered**, and the cache
  and lexicon record them in preference to the configured gateway. Without that,
  a card written by the fallback is filed under the primary and
  `/admin/ai-feedback` blames the wrong model for a bad sense. Enrichment returns
  bare suggestions with no provenance to read, so it still falls back to the
  configured values.
- **A fallback naming an unfunded account is worse than no fallback** — it looks
  like resilience and only reveals itself the minute the primary dies. Hence the
  empty default and the boot-time check that every gateway in the chain has a key
  and a model.
- **Response contract**: field-by-field mapping to the v7 design, and the client
  wiring it implies, is in [ai-card-magic-contract.md](docs/ai-card-magic-contract.md).
  Renaming a `MeaningSuggestion` field is a breaking change for that screen — update
  the doc in the same commit.

### Lookup cache

Lookups repeat heavily across the user base, so `look_up_meanings` is served from a
shared Postgres cache — `CachingAIService`, a decorator over the `AIService` port, so
it applies to every provider and `AIStudioService` stays unaware of it. Stories are
never cached (their word set is one learner's Leitner boxes).

- **Key**: `(normalized input, native_language, age_bucket, PROMPT_VERSION)`, hashed.
  `interests` is deliberately **not** in it — themed examples would make every key
  unique and the cache would stop existing. `AgeRange`'s eight values collapse to three
  buckets, since only child/teen/adult changes the text.
- **`PROMPT_VERSION` in [prompts.py](app/infrastructure/ai/prompts.py) MUST be bumped
  with every prompt or lookup-schema change.** It is part of the key, so bumping it
  retires every card the old prompt wrote — no purge, no migration. Forgetting is the
  one way a prompt improvement silently fails to reach existing learners.
- **Two tables**: `ai_lookup_entries` holds the senses keyed by *resolved* term;
  `ai_lookup_aliases` holds one row per thing a learner *typed*, with its own
  `status`/`notice`. So a typo, a sentence, and the correct spelling share one
  paid-for entry. Inputs over `MAX_ALIAS_INPUT_CHARS` get no alias — a sentence is
  never retyped, and long free text is the only input likely to carry something
  personal.
- **Never user data.** No `user_id` anywhere in these tables, and a learner's edits to
  a card go to `words` and never back into the cache — one person's wording must not be
  served to everyone. Only what a provider produced is stored, at call time, whatever
  the learner does next.
- **Never load-bearing.** Every cache read/write is best-effort: a failure is logged
  and the provider's answer is served anyway. Stored payloads are re-validated on read
  ([lookup_cache_payload.py](app/infrastructure/db/lookup_cache_payload.py)) and a row
  this deploy can't read counts as a miss.
- `AI_CACHE_ENABLED=false` bypasses it for debugging a provider in isolation. Leaving
  it off in production means paying full price for every repeat of every word.

### Phonetics on the card

`words.phonetic` holds the IPA shown under the term on the card front. It is
**carried, never generated** — the dictionary supplies it, and it is left blank
rather than guessed, because a confidently wrong transcription teaches a learner
to mispronounce a word. Nothing may ask a model for one.

- **NULL and `""` are different, and the difference is load-bearing.** NULL means
  *no answer yet*; `""` means *the dictionary answered and this word has no IPA*
  — roughly a third of them. Without the distinction the backfill would re-fetch
  the same permanent misses nightly, forever. Both render as nothing on the
  client, which never has to tell them apart.
- **The client supplies it for free.** `POST /words` accepts `phonetic`, and the
  value came from the `/ai/lookup` that produced the card, so no extra call is
  made on the write path.
- **`vocably.ai.backfill_phonetics`** ([phonetics.py](app/tasks/phonetics.py))
  covers everything else: hand-written cards, rows older than the column. It is
  keyed by **term, not card** — one lookup answers for every learner who typed
  that word — and it is a no-op while `DICTIONARY_ENABLED` is off, or a
  background job would be making calls the request path is configured not to.
- **A lookup that fails is never recorded as "this word has no IPA".** The
  dictionary port collapses a miss and an outage into the same `None`; writing
  `""` there would let one bad afternoon permanently silence a set of cards. Such
  terms stay NULL, which is why `list_terms_missing_phonetic` orders **randomly**
  — under any stable order a few unknown words would sit at the head of the queue
  and consume every run.
- **Editing `term` clears `phonetic`** unless the same request supplies a new one
  (`WordService.update`). A transcription of the old spelling is a wrong
  transcription. The client applies the same rule to its add-word form.
- Copies from Explore carry it: how a word is pronounced is a property of the
  word, not of whose deck it sits in.

## Shared decks, and where study progress lives

A deck is shared as **the same deck**, not a copy: a word an editor adds is a
word every member sees, while each member holds their own boxes against it.
That is impossible while progress lives on the card, which is why `words` was
split.

```
words(id, deck_id, created_by_user_id, unit_id, term, meaning, …)   -- the card: shared
word_progress(user_id, word_id, deck_id, box, due_at, review_count, …)  -- per learner
  PRIMARY KEY (user_id, word_id)
```

- **`words.created_by_user_id` is attribution and nothing else.** It is never
  an authorization check. Who may read or edit a card is deck membership. If you
  find yourself comparing it to `current_user.id`, that is the bug.
- **Membership is the only access check.** `deck_members(deck_id, user_id, role)`
  answers it, through `DeckAccess`
  ([deck_access.py](app/application/services/deck_access.py)) — one place, on
  purpose, because getting it wrong in one of four places is a data leak.
  `decks.user_id` is the creator column and must not be read for access.
  Roles: owner manages members and deletes the deck; editor changes words and
  units; viewer studies. An unknown role parses to **viewer** — fail closed.
- **A non-member gets 404, never 403.** A 403 confirms that a deck or card with
  that id exists, which is exactly what someone probing ids wants to learn. A
  *member* who lacks the role for an action does get 403 — they already know it
  exists. Grading is always allowed to any member: study is not an edit.
- **Deleting is the owner's; leaving is everyone else's.** `DELETE /decks/{id}`
  is `require_manage`, so an editor with every right over the words still
  cannot destroy the deck they live in. The counterpart is
  `DELETE /decks/{id}/leave` (`DeckSharingService.leave`), which removes exactly
  one `deck_members` row: the deck leaves *your* list and nothing is deleted —
  the Telegram rule, and the reason a member never needs the owner to notice.
  The owner is refused with **409**, not obeyed: leaving would strand a class's
  deck with nobody who can manage it. Progress rows stay behind, as in
  `remove_member`, so rejoining restores the boxes.
- **`GET /decks` carries `role`/`is_owner`.** It comes off the membership row
  the deck list is already joined to (`list_for_user_with_role`), so the client
  can offer "delete" or "leave" per deck without one `/membership` request each.
  It is a convenience for the UI and never an authorization decision — the
  server re-checks on every write.
- **Progress rows are created lazily.** Only `grade` and `start` write one, via
  an upsert. A missing row reads as `WordProgress.unstudied` — box 1, due now,
  counters zero — so sharing a 500-word deck with a class of thirty writes
  *nothing*. Reads are `words LEFT JOIN word_progress`, and the `user_id`
  predicate belongs in the **ON clause**: in `WHERE` it silently becomes an
  inner join and every never-studied word disappears, which is most of them.
- **`word_progress.deck_id` is a live mirror** of `words.deck_id`, kept in step
  by `SqlAlchemyWordRepository.update` when a card moves deck. It exists so
  per-deck aggregates and the roster never join `words`. This is deliberately
  the *opposite* of `word_reviews.deck_id`, which is frozen at review time —
  do not unify them.
- **Cascades carry the policy.** `ON DELETE CASCADE` from `users` lands on
  `word_progress`, never on the card: a member leaving must not delete a class's
  vocabulary. `words.created_by_user_id` is **`ON DELETE SET NULL`** and
  nullable — attribution is exactly what may be lost when someone leaves, and a
  card an editor wrote belongs to the deck. Progress rows survive a member
  leaving a deck, so rejoining restores their boxes; every aggregate is scoped
  through `deck_members`, so those rows are invisible until then.
- **No user-facing request may scan `words` per learner.** `/study/overview` and
  the deck list both fold a single `tally_by_deck_and_box` result. The overview
  used to fetch every due row and count it in Python; do not reintroduce that.
  The roster is the other trap: it batches its member lookup, and
  `test_deck_sharing.py` counts SQL statements to keep it that way.
- **Account deletion (`DELETE /users/me`) is an application rule, not an FK.**
  It refuses with 409 while the caller owns a deck someone else is in, naming
  the decks. A foreign key cannot see whether a deck is shared, and the column
  that would destroy it is `decks.user_id` — `RESTRICT` on
  `words.created_by_user_id` was tried and made *every* account undeletable,
  because Postgres checks it before the deck cascade removes the user's own
  cards. **Order matters in the flow**: delete the user's own decks first, or
  the `SET NULL` fires against cards whose deck is being cascaded away in the
  same statement and fails on the deck foreign key.

### A new word's first review is tomorrow

A card is **never due on the day it is added**. Writing a word down is already
the first exposure, and answering it thirty seconds later tests short-term
memory rather than recall — the interval is the whole mechanism, which is why
every box interval starts at a day and the first one does too.

- **The boundary is the learner's day, not a 24-hour clock.**
  `WordProgress.first_due_at(day_start)` is `day_start + 1 day`, where
  `day_start` is `calendar.day_start_for(user.timezone)`. A word added at
  breakfast and one added at midnight both come up in tomorrow's reviews,
  whenever the learner sits down. `now + 24h` would hide a word added at 9am
  from someone who studies at 8am, which reads as the app losing it.
- **No row is written to say so.** A missing progress row still means
  "unstudied", and `WordProgress.unstudied` now derives the due date from
  `words.created_at`: added today → due tomorrow, added earlier → due now. In
  SQL that is one comparison, `_is_due()`: `wp.due_at <= now` when a row exists,
  otherwise `words.created_at < day_start`. The laziness is untouched.
- **`day_start` is a keyword on every read that depends on it** — `list_due`,
  `list_for_user`, `get_for_user`, `tally_by_deck_and_box` — because timezones
  belong to the service layer. `StudyService`, `WordService` and `DeckService`
  all resolve it from the user (which is why `DeckService` now takes a
  `UserRepository`). Passing `None` accepts a UTC boundary and is only honest
  for reads that ignore due dates, like the story generator's word list.
- **Starting a word is meeting it**, so `start_words` schedules its first
  review for tomorrow too, not for the moment of the tap.
- **Same-day study is still possible, deliberately.** `build_session` falls back
  to the learner's words when nothing is due, so "practice anyway" works the
  evening someone adds their first ten. What changed is that the *queue* no
  longer pushes them.
- Tests that want a due queue call `sleep_on_it()` (tests/api/conftest.py),
  which moves the cards back a day rather than the clock forward.

### A saved deck's words wait to be started

`deck_members.self_paced` decides what a *missing* progress row means, and it is
the one place the lazy-row design carries a second meaning:

| `self_paced` | no progress row means | set by |
|---|---|---|
| `false` | unstudied — box 1, due now, in the boxes (what it always meant) | `DeckService.create`, i.e. every deck someone builds |
| `true` | **not started** — not due, not counted, not in a session | Explore copy, accepted share, `add_member`, invite code |

The problem it solves: saving "504 Essential Words" used to drop five hundred
cards into one day's review queue, because every one of them read as new-and-due
the moment the copy landed. The queue is the product; burying it is how someone
stops opening the app.

- **The whole feature is one SQL expression**,
  `SqlAlchemyWordProgressRepository._is_started()` — a progress row exists, or
  the membership is not self-paced. Every read composes it. A query that forgets
  it either hides a learner's own new words or floods them with a stranger's.
- **`tally_by_deck_and_box` groups by it rather than filtering on it.** The deck
  screen still says "504 words" while the boxes say "12 of them are yours", so
  `DeckView` carries both `word_count` (the deck's size, the same for every
  member) and `started_count`. `progress_pct` is measured over *started* cards —
  against the whole deck it would read 0% for months and tell the learner their
  work counted for nothing.
- **`POST /decks/{id}/start`** takes `word_ids`, `unit_id` and/or `count`, which
  compose: "these three", "all of Unit 3", "the next ten", or — with no selector
  at all — the whole deck. `require_read` is enough: what it writes is the
  caller's own queue, so a viewer of a class deck may start words in it exactly
  as the owner may. Idempotent, and it never resets a box someone has moved.
- **`POST /decks/{id}/unstart`** is the undo behind "Added 20 words · Undo". It
  deletes only rows with `review_count = 0`: a card that has been answered holds
  real progress, and an undo is not a delete.
- **"The next ten" is the next ten of the book.** `list_unstarted` orders by
  `(created_at, id)` ascending — the exact reverse of the word list's
  `(created_at, id)` descending — so the two can never disagree, ties included.
  That is also why `copy_deck_to` now **preserves each card's `created_at`** and
  reads the source in order: stamping five hundred copies with one timestamp
  left the deck in uuid order and threw the course's sequence away.
- **Adding your own card to a self-paced deck starts it.** `WordService.create`
  reads `member.self_paced` and writes the row. Whoever typed the word is
  plainly learning it; asking them to then add it to their own boxes would be
  the second step this feature exists to remove.
- **Nothing was backfilled.** Every membership that existed before the migration
  is `false`, so no one's due queue, streak or memory strength changed the night
  it deployed. Self-pacing applies to decks saved from then on.
- **Old clients degrade quietly.** `WordOut.started` is additive and an unstarted
  card still carries box 1 / due-now placeholders, so an Android build that
  predates the field renders the deck exactly as it always did — it just sees
  nothing due until the learner starts something on a newer client.
  `tests/api/test_self_paced_decks.py` holds all of it.

### Writes that two requests can reach at once

A double-tapped button is the normal case, not an edge case, and each of these
was a real bug found by hammering a running server:

- **Grades increment counters in SQL**, never write back a value read earlier.
  Read-modify-write made six simultaneous grades land as one, leaving
  `review_count` disagreeing with `word_reviews`. `record_grade` returns the row
  that actually landed, so the response is the truth rather than the hope.
  `box`/`due_at` stay last-writer-wins: one card can only have one schedule.
- **Memberships insert with `ON CONFLICT DO NOTHING`** (`add_if_absent`).
  Check-then-insert turned a second tap on an invite link into a 500. `DO
  NOTHING` rather than `DO UPDATE`, so re-tapping a viewer link cannot demote a
  member the owner has since promoted.
- **The invite row upserts on `deck_id` and never rewrites `code`** — reopening
  a link must not invalidate one already handed to a class.
- **The streak banks in one guarded statement** (`bank_day`), so two sessions
  finishing together advance it once. Its rowcount is what says which request
  crossed the goal — see "The streak advances once a day".
- **A handle conflict is translated at the constraint**, in
  `SqlAlchemyUserRepository.update`. `/users/username-available` is advisory;
  the unique index decides, and the loser of a race gets a 409 with copy rather
  than a stack trace.

`tests/api/test_concurrency.py` holds all of these. One of them needs truly
independent sessions and is skipped on the SQLite run.

### Units

`deck_units` is optional grouping. A deck with no units renders exactly as it
did before the feature, and a card may belong to **no** unit — there is no
"uncategorised" unit. `words.unit_id` is `ON DELETE SET NULL`, and that **is**
the product rule: deleting a unit keeps its cards and drops them back into the
deck, which is why the client asks for no confirmation. Order by `position`,
never by name — "Unit 10" sorts between 1 and 2.

`PATCH /words/{id}` treats an **omitted** `unit_id` as "leave it alone" and an
explicit **null** as "remove from its unit". `x is None` cannot tell them apart;
the router reads `model_fields_set`. Conflating them lets a client older than
units silently ungroup every card it edits.

### Invite links

An invite code is a **bearer credential**: CSPRNG, ~65 bits, unique-indexed.
The client's local stand-in derives a 6-character code from `deckId.hashCode`
and is a UI placeholder — never copy it. `deck_invites` is keyed by deck, so
re-opening a closed link returns the same code; one already handed to a class
must keep working. A bad code, a closed one and an expired one all answer the
same 404. `POST /decks/join` is rate-limited per user *and* per IP.

**Only the owner opens a link, and only through `POST /decks/{id}/invite`.**
Nothing else may set `is_open`. `share()` used to end by switching it on and
returning the code so that the sharer had something to paste — so naming one
student by handle left a live, deck-wide join credential on the deck that
nobody had asked for and nothing on screen reported, and the next share
re-opened a link the owner had deliberately closed. It now returns the code of
an already-open link and `""` otherwise: there is nothing to paste when there
is no link, and returning a code `join` would refuse is worse than returning
nothing. `ShareDeckOut.code` stays a required string so older clients keep
parsing the response; they simply get an empty box where the code was.

**Not backfilled.** Decks whose link this opened before the fix are still open,
because a code already handed to a class must keep working and closing it
silently would break exactly the case invite links exist for. Owners can close
theirs from the share sheet's switch, which now tells the truth about what is
open.

**Known client gap:** nothing yet parses `https://app.vocably.ir/join/<code>`
into a `joinByCode` call, so the flow is copy-and-paste until the PWA gets a
`/join/:code` route and Android gets an App Link.

### Days, weeks, and the activity rollup

Every "today" here is a local question — a streak, a daily goal and the roster's
weekly figures all turn on where a day starts, and a learner in Tehran was
getting a UTC boundary at 03:30 local. `users.timezone` holds an IANA name
(NULL means UTC) and
**[calendar.py](app/domain/services/calendar.py) is the only place a day or week
boundary is computed.** Weeks start Monday, matching the client. Do not scatter
`date.today()` through services.

`daily_deck_activity(user_id, deck_id, day, reviews, due_reviews, mastered)`
backs the roster's weekly numbers. It exists because `CLAUDE.md` forbids
user-facing aggregation over `word_reviews`, and a roster of thirty students
would scan that log thirty times. Counters ride along on the transaction the
grade already opens, bucketed by the learner's local day; `mastered` counts only
the transition *into* box 5 (`ReviewApplied.became_mastered`), and `due_reviews`
only the answers the scheduler had actually asked for (see the streak, below).
The roster is two grouped queries for the whole class — the N+1 here is the
obvious way to write it wrong.

### One box, rather than the whole library

`GET /words?box=N` narrows the word list to one Leitner box. The app's box
roster reads it; without it that screen fetched every card the learner owns and
filtered on the device, which for somebody holding "1100 Words You Need to Know"
is eleven hundred rows to show one box.

- **It implies started**, and that is not a shortcut. A card nobody has started
  is in no box at all, and the box-1 placeholder a missing progress row reads as
  would answer `box=1` with a whole self-paced import the learner has never met
  — exactly what self-pacing exists to prevent.
- **The filter is `_box()`**, a named expression beside `_is_started()` and
  `_is_due()`, and `tally_by_deck_and_box` now uses it too. One definition of
  "which box", so the roster and the home screen's five figures cannot disagree
  — `test_it_agrees_with_the_memory_strength_tally` is that assertion.
- **It composes with `deck_id`** and spans every deck otherwise: a stage is a
  fact about the learner, not about one deck. Two members hold two rows against
  one `words.id`, so it is emphatically *their* box.
- **Additive.** An Android build that predates the parameter omits it and lists
  everything, exactly as before, which matters because such a build outlives the
  deploy by weeks.

`tests/api/test_list_words_by_box.py` holds it.

### Moving a card to a box is not reviewing it

`POST /study/words/{id}/box` takes a target `box` and moves the card there. It
exists for box 5: a mastered card does not come back for three weeks, so a
learner who knows they have forgotten one has no way to say so through the
review loop — its whole answer is "we will ask you in twenty-one days".

**The contract is what it does not do.** No `ReviewEvent`, no XP, no
`daily_deck_activity` row, no `last_studied_on`, no `_settle_day`. Grading
`again` lands on the same box and does all five, which is why it is the wrong
implementation however tempting the one-liner is: a learner tidying fifteen
mastered words would earn ninety XP for reviewing nothing, could bank the daily
goal and advance the streak without answering a card, and would publish fifteen
reviews that never happened to everyone else in a shared deck's roster.
`WordProgress.move_to_box` is the counterpart to `apply_review` for exactly this
reason — a review is evidence about memory and records itself as such; a move is
the learner correcting the scheduler's belief.

- **A target box, not a bare `/reset`.** That is what makes the client's undo
  the same call with the box the card came from. A one-way reset needs a second
  endpoint to undo it, or none at all.
- **The schedule is the target box's own**, `day_start + interval_for(box)` —
  the same expression `leitner.review` uses, so a card *moved* to a box is due
  exactly when a card *graded* into it would be. Box 1 therefore comes back
  tomorrow rather than in this minute (the learner has just said they do not
  know it; asking again in thirty seconds measures nothing), and moving back up
  restores box 5's twenty-one days rather than leaving the card due tomorrow.
- **`mastered_at` is never stamped by a move, and never cleared by one.** It
  exists so `mastered_at - first_reviewed_at` measures how long a card took to
  learn, and a hand-set box did not learn it; on the way down, it already
  records that mastery was once reached, which stays true.
- **A card nobody has started is refused with 409.** Putting one into the boxes
  is `POST /decks/{id}/start`; a scheduling endpoint must not be a back door
  into it, or a learner would find a word in their queue they never took on.
  Note this bites on shared decks too — `add_member` is self-paced, so a student
  starts a card before they can move it.
- **`set_box` is still an upsert**, because "started" and "has a progress row"
  are different questions: a card in a deck the learner built is in their boxes
  from creation and has no row until something writes one. On conflict it moves
  three columns only, so a real review's counters survive.
- Permitted to anyone who can **read** the card, exactly as grading is — what it
  writes is the caller's own queue, which nobody else can see. A stranger gets
  404 rather than 403, so the refusal cannot confirm another class's card exists.

`tests/api/test_set_word_box.py` holds it, and most of what it holds is a
negative: every assertion in `test_moving_a_card_is_not_a_review` fails if this
is ever reimplemented as a grade.

### The streak advances once a day, when the day's goal is met

**One rule:** the streak advances when the day's goal is met, at most once per
local calendar day. The goal is met by *reviewing* — either `reviews_today >=
daily_goal`, or the day's queue was handed out and is now empty.
[streak.py](app/domain/services/streak.py) is the whole rule; `StudyService`
supplies the evidence and nothing else decides.

It used to advance on the first graded card of any day, and was written only
there. That was wrong in two directions at once, and both are worth keeping in
mind before loosening any of this:

- **It was too easy to earn.** One card held a streak, which is not a day's
  studying. Adding words is deliberately *not* a path to the goal either: a card
  added today is not due until tomorrow (see "A new word's first review is
  tomorrow"), so a goal satisfiable by typing ten words would let somebody hold a
  300-day streak having never reviewed anything.
- **It was never settled on a day nobody studied**, so a learner who missed two
  days kept seeing the old number — correct-looking, stale, and wrong — until
  their next review silently reset it to 1. They were never told they had lost
  it, and the figure on screen while they could still have saved it was a lie.
  `settle()` runs on `GET /study/overview` and `GET /users/me`, writes back
  narrowly, and at most once a day.

Three columns carry it. `users.streak_last_day` is the last day that *counted*
— banked **or** rested — and is what the consecutive-day arithmetic measures
from. `users.streak_banked_on` is the last day the goal was met, and is the
once-a-day lock. `users.last_studied_on` stays and keeps its own, different
meaning: the last day anything at all was reviewed. Conflating the last two is
the original bug.

**Banking is one guarded statement.** `UserRepository.bank_day` updates where
`streak_banked_on < today` and derives the new value in SQL, so a session
finishing on the phone and one in the PWA in the same second cannot both
collect — the same reasoning as the daily-goal XP award's partial unique index,
and it belongs under "Writes that two requests can reach at once". Its rowcount
is the only trustworthy answer to "did this request cross it", which is what a
client may celebrate on.

**A day has three states**, reported as `day_state` on the overview:
`open` (work outstanding), `banked` (goal met; the streak has moved and is
locked) and `rest` (nothing was due — preserved, not advanced, never
celebrated). `banked` is read from `streak_banked_on` and nowhere else: a
separate "is the goal met" answer was tried and removed, because it let a read
report a day as won that no write had ever banked.

Two consequences to know:

- **A rest day is credited only to someone who opens the app.** Reviewing a card
  rewrites its `due_at`, so what was due on a past day is not reconstructible
  from `word_progress` — an unattended zero-due day cannot be excused after the
  fact. Three days away with nothing due still lapses. A nightly job is the only
  thing that would change that.
- **`due_reviews` is why the light-day path is safe.** "The queue is empty" is
  true of a brand-new deck from the moment it is created, since all of its cards
  are tomorrow's work. Counting scheduled answers separately is what stops one
  review of a fresh import banking the day.

**Winning the day and being told about it are two locks, not one.**
`streak_banked_on` says the day was *won* — it drives `day_state`, the at-risk
flame and the arithmetic, and it must go on saying "banked" for the rest of the
day whoever has been told what. `users.goal_celebrated_on` says somebody has
been *told*, and is claimed through `POST /study/day/celebration`.

That endpoint exists because the client's lock could not work. The celebration
was gated on a `yyyy-mm-dd` stamp in each device's own storage, which stops one
device celebrating twice and cannot stop two devices celebrating once each: a
learner signed in on Android and in the PWA met one goal, and the second device
later read `day_state: banked` on an ordinary refresh and congratulated them
again. `claim_goal_celebration` is `bank_day`'s guarded statement with a
different predicate, so its rowcount is again the only trustworthy answer and
two devices asking in the same instant cannot both collect.

It answers three ways, and the two refusals are **not** interchangeable.
`taken` is final for the day. `unbanked` means the goal has not been met yet —
a client counts the day's reviews on the device and can cross the goal a round
trip before the grade that banks it has landed, so this is an ordinary "ask
again". Collapsing it into `taken` would make the client stamp its own lock on
an answer that only meant "too early", and the learner who had just earned the
celebration would never see it. A rest day reads as `unbanked` too, and is
never celebrated — the existing rule.

The column is deliberately **not backfilled** (migration `b8e2f47c19d3`): NULL
means "nobody has been told", so on the morning after deploy every learner whose
day is already banked is eligible for exactly one celebration. Backfilling from
`streak_banked_on` looks tidier and would silently swallow the celebration of
anyone who met their goal in the hours before the deploy.

`tests/unit/test_user_streak.py` holds the rule, `tests/api/test_streak.py` the
endpoints, the race and the claim.

### Handles

`users.username` is the one user-chosen string other people type. Stored
already-lowercased behind a unique index — normalising in the application would
let two casings both exist. Reserved names
([usernames.py](app/domain/services/usernames.py)) are refused as *invalid*
rather than taken, so the availability endpoint answers identically whether or
not anyone holds them. `/users/username-available` is capped **per user through
Redis**: the in-process limiter multiplies its budget by the worker count, which
is fine for SMS spend and wrong for an endpoint that answers "does this person
exist" for any string. An unreachable Redis degrades to per-worker, never open.

`GET /users/search?q=` finds people to share a deck with, and its shape is the
consent decision it carries:

- **Handles only, by prefix.** Never the display name. A handle is the one
  string a learner picks *so that* other people can address them; a name is
  not, and making it searchable would publish something nobody opted into.
  Someone who wants to be unfindable holds a handle nobody would guess.
- **Two characters minimum, eight results maximum**, both in
  `usernames.search_prefix` / `UserService.SEARCH_LIMIT`. One letter matches a
  large slice of the table and answers a question nobody has asked yet; the cap
  reaches SQL, so a two-letter prefix costs the same as a whole handle.
  Ordered by handle length then alphabetically — the length past the prefix is
  how far a handle is from what was typed, so the exact match always leads and
  ties never reorder between calls.
- **A prefix too short, malformed, or unusable answers `200` with an empty
  list**, not a 422. The caller is typing.
- **Capped tighter than the availability check** (`user_searches_per_user_per_hour`,
  60 vs 120) through the same Redis limiter: one call here returns a page of
  real handles rather than a yes/no about one guess, so walking the namespace
  with it is that many times cheaper. It is called on a debounce, so a teacher
  sharing with a class never comes near the limit.

### The error envelope

4xx bodies carry **both** `error.code`/`error.message` and a top-level `detail`,
because the two clients read different keys: vocably-admin reads `error.code`,
and the Flutter client's `ApiClient._extractDetail` reads `detail` and otherwise
shows "Request failed (409)". 4xx messages on the sharing, units and friends
paths are **user-visible copy** — write them as such, and keep them in English.

## Feedback: what a learner tells us

Two endpoints, two tables, and — this is the whole design — **two opposite
standards**. Collapsing them into one `feedback` table would put a nullable
message on every rating, a nullable sense index on every report, and a
discriminator at the front of every query; they share nothing but the word.

**`POST /feedback/report` is loud.** A written bug, idea or complaint from
Settings. Somebody took the trouble, so the only thing that can be rejected is
the message itself — the one field they typed and the one they could fix. An
unrecognised `kind` becomes `other` and every piece of client metadata is
*truncated* rather than validated: none of it is worth a 422 that costs somebody
the paragraph they just wrote. Rate-limited per user
(`feedback_reports_per_user_per_hour`), because it is the only endpoint in the
app that writes unbounded free text on request.

**`POST /ai/feedback` is silent.** A thumb on one AI-written card back. The
client fires it and forgets it, and there is nowhere on that screen to explain a
refusal — so anything that can be tolerated is: an unreadable `rating` reads as a
withdrawal, an unreadable `reason` is dropped and the rating is still stored, and
a lookup we cannot resolve is accepted with blank provenance. Two rejections
survive, and only two: a missing `lookup_id`, and a `sense_index` the deck
provably did not have.

It lives on the `/ai` router rather than under `/feedback` because it is the
second half of `/ai/lookup` — no client has one without the other.

**A verdict is identified by `(user_id, lookup_id, sense_index)`** and stored as
an upsert. That is what makes the endpoint idempotent under the retries a silent
client can make without telling anyone, what lets somebody change their mind
without stacking rows, and what keeps "how many people liked this card" a
straight count instead of a last-per-user window. `rating: "none"` **deletes** the
row rather than storing an opinion nobody holds — tapping the lit thumb again.

**Nothing re-stores what was rated.** `lookup_id` is
`LookupCacheKey.digest()` for the resolved term — the same value as
`ai_lookup_entries.entry_hash` — and that entry's `payload` already holds every
sense the provider returned. It is deliberately **not** a foreign key: entries
are swept when a prompt version retires, and a verdict on a retired prompt is
exactly the record worth keeping. So four columns are denormalised at rating
time (`term`, `prompt_version`, `provider`, `model`), read from the entry where
there is one and stamped from this deployment's own configuration where there is
not. Prefer the entry: the two differ precisely when a deploy landed between the
lookup and the thumb, and the older answer is the true one.

`AIStudioService` computes the id and returns a `LookupView` rather than a bare
`LookupResult` — the id is a fact about the cache key, which no AI adapter should
have to know. It is empty exactly when there are no senses, and the client
renders no control then, the same rule an empty `phonetic` follows.

**`user_id` is nullable with `ON DELETE SET NULL` on both tables**, not
`CASCADE`, for two different reasons. A bug does not stop existing because the
reporter left. And a rating is not personal data at all — its value is entirely
in `(lookup_id, sense_index, rating)` — so deletion anonymises it rather than
destroying a signal about card quality that was never about the rater. In both
cases the deletion still removes every link back to the person, which is what it
is for.

**There is no `status` column.** Nothing in the API can move a report to
"triaged", and a column no endpoint writes is a column that lies. Triage state
arrives with the endpoint that can change it.

**Reads are admin-only**: `GET /admin/feedback` (newest first, filterable by
kind) and `GET /admin/ai-feedback` (the overall up/down split, then the rated
senses worst-first with the three reasons counted). Both take `CurrentAdmin` —
that rule is not negotiable — but they are reached through `FeedbackServiceDep`
rather than `AdminServiceDep`, deliberately: `AdminService` aggregates over
*other features'* tables, and feedback has its own. Rows are per **sense**, not
per lookup: a word whose second card is wrong and whose first is fine is a
fixable prompt problem, and averaging the two hides it.

**Nobody is notified.** `FeedbackNotifier` is a port with one implementation
(`NullFeedbackNotifier`), so pointing it at a webhook, a mailer or a tracker is a
change to `get_feedback_notifier` and nothing else. Any real adapter must keep
two rules: notifying can never fail the submit (the service swallows and logs),
and it must not block the response — it belongs on the Celery `default` queue,
handed a report id.

## Explore, sharing, friends and XP

**Saving from Explore takes a copy; sharing with a person shares the deck.**
That distinction is the whole design and is easy to invert by accident:

- `POST /decks/public/{id}/import` **copies** the deck, its units and its words
  ([deck_discovery_repository.py](app/infrastructure/db/repositories/deck_discovery_repository.py)).
  A published deck is a starting point, so editing your copy must not change
  anyone else's. The copy is private and credits the copier — inheriting
  `is_public` would let one popular deck spawn a hundred listings, and
  inheriting the original author would let their account deletion touch rows in
  a deck they have nothing to do with. Progress is never copied: an absent row
  already reads as box 1, due now.
- **A published deck can be read before it is taken.** `GET /decks/public/{id}`
  returns the listing plus its **sections** (name, position, card count), and
  `GET /decks/public/{id}/words` returns the cards a page at a time, optionally
  one `unit_id`. Saving a five-hundred-word deck is a decision about the next
  month of someone's studying, and the only way to see inside one used to be to
  take it. Two endpoints rather than one because a coursebook's *shape* is
  twelve lessons of forty — drawing that must not fetch two thousand cards.
  `PublicWordOut` is deliberately **not** `WordOut`: `box`, `started` and
  `due_at` are one learner's progress and this reader has none, so sending
  placeholders would be a claim about a deck they have not begun. Both endpoints
  check `is_public` **first** and 404 otherwise — this is the one place card
  content leaves a deck's membership, and it is only acceptable because the
  owner published it.
- **`decks.copied_from_deck_id` is why Explore can say "Saved".** Set when a
  copy is made, read back as `PublicDeckOut.saved` via a correlated EXISTS
  against the browsing user. Provenance only — the copy is independent, and
  `SET NULL` means unpublishing the original never touches it. Nothing was
  backfilled, so copies taken before the column existed read as unsaved; the
  alternative, remembering it on the device, is wrong after a reinstall and
  wrong on the second device the same account is signed into.
- `POST /decks/{id}/share` + `POST /decks/shared/{id}/accept` make the
  recipient a **member of the same deck**. `deck_shares` is the pending offer;
  accepting writes a `deck_members` row. Only someone who could already invite
  may share, so a viewer cannot hand a teacher's deck around. Declining deletes
  the offer and tells the sender nothing.
- **`GET /decks/shared` is the recipient's inbox: unanswered offers only.**
  Accepting *deletes* the offer, exactly as declining does — the two answers
  differ in what they leave behind, not in whether the question is over. It used
  to flag the row and keep it, so the recipient's Shared tab showed a deck taken
  months ago as a card with no action left on it, and went on showing it after
  the owner had removed them: an offer outliving the membership it created. It
  also broke re-inviting somebody, since the upsert met an already-accepted row
  and wrote a second invitation nobody ever saw. The list additionally excludes
  decks the user is already a member of, for the one path that deletes nothing —
  a recipient who joins by invite code while an offer sits unanswered.
  `deck_shares.accepted` survives as a column and on the wire, always false on a
  row that exists, because an Android build reads the field and lags the deploy
  by weeks.
- **The role rides on the offer**, not on a membership created ahead of it.
  `ShareDeckIn.role` is what *accepting* will make them; it defaults to viewer
  so a client that omits it cannot widen access, and `owner` is downgraded to
  viewer rather than refused — the same fail-closed downgrade every other role
  entry point in `DeckSharingService` makes. Nobody joins a deck because
  somebody else decided it, so the sender must never call `POST
  /decks/{id}/members` to "complete" a share; that endpoint is for an owner
  placing someone directly.
- `GET /decks/{id}/shares` is the sender's half: **pending offers only**, for
  whoever may invite. Accepted ones are memberships and belong to the roster —
  reporting the same fact in two vocabularies is how a client screen becomes
  confusing — and declined ones no longer exist, which is deliberate: an offer
  that can be made again is kinder than a permanent record of a refusal, and
  the sender is not told either way.
- A share id that is not yours **404s**, like everything else keyed by id.

**The word the learner reads is "username"; this file and the code say
"handle".** A deliberate split, and the one thing to keep in step: these
messages are *copy*, not error codes — the app renders `detail` verbatim — so a
string here that still says "handle" puts a second word for one thing on a
screen whose own labels say username. Change them alongside `l10n.dart` in the
app. The identifiers (`username` columns, `get_by_username`, the handle locals)
are unaffected either way.

**Adding a friend is an offer; sharing a deck is not.** Friends began as a
recency list rather than a social graph — one-directional and consent-free,
because the row revealed nothing the sharer did not already know, having typed
the handle from memory. `/users/search` ended that reasoning: a handle is
*found* now, and the person on the other end was never told, could not refuse,
and could not see it had happened. So `friend_links.accepted` splits the two:

- `POST /users/me/friends` writes a **pending** row and returns the request. It
  is idempotent and never demotes a friendship — a stale client re-asking
  somebody already accepted must not reopen a settled question.
- `GET /users/me/friends/requests` is the recipient's half and `GET
  /users/me/friends/requests/sent` is the sender's, over the same rows read from
  the other end; `GET /users/me/friends` is accepted rows only, because a
  request nobody answered is not a friend and listing one would tell the sender
  something untrue.
- **The sender's half deliberately did not exist**, on the reasoning that
  declining is silent and never reported back, so a list of unanswered requests
  doubles as a list of people who may have said no. That cost more than it
  protected: somebody who asked got a toast and then no record anywhere that
  they had asked, could not tell an unanswered request from one that never left
  the phone, and had no way to take one back. Every product that ships this
  shows the sender what they sent, and for that reason. The silence that
  mattered survives — a declined request leaves the list exactly as an accepted
  one does, and only the appearance of a friendship separates them.
- `DELETE /users/me/friends/requests/sent/{username}` withdraws one, and is
  deliberately **not** `DELETE /users/me/friends/{username}`: that unlinks in
  both directions whatever the state, so a request accepted between the tap and
  the call would be answered by unfriending somebody who had just said yes. The
  cancel touches an unaccepted outgoing row and nothing else.
- Accepting writes the **reciprocal** row. A friendship somebody agreed to is
  mutual, and `unlink` deletes both directions for the same reason — half a
  removed friendship is somebody still holding you on a list you are no longer
  on. Declining deletes the row, tells the sender nothing, and leaves them
  askable; a refusal is not a record this product keeps.
- Accepting a request that is not there **404s**, exactly as a share id that is
  not yours does: "declined a moment ago", "never existed" and "addressed to
  somebody else" have to be one answer, or the endpoint becomes a way to ask who
  has been asking whom.
- **Sharing a deck still links the recipient outright**, which is why a handle
  is only ever typed once. It is a stronger act than the request it would
  replace, the recipient has a deck offer of their own to answer, and the sharer
  already knew the handle — two questions about one act is one too many.
- **Accepting the deck is what makes that friendship mutual.** The share writes
  the sender's half only, and until this it wrote nothing else ever: the sender
  held the recipient, the recipient held nobody, and taking somebody's deck left
  them off your own friends list for good. A friendship one person holds is not
  one. `DeckDiscoveryService.accept` writes the reciprocal link, at the first
  moment the recipient has actually agreed to anything — which is exactly why no
  friend request is sent beside the deck offer, and why declining writes
  nothing. It needs `SharedDeckView.from_user_id`, which is `UUID | None`: the
  offer outlives a sender who deletes their account, and then there is nobody to
  befriend rather than a friendship to invent.

Existing links were backfilled to accepted (`a1d47f9c2b58`): they were made
under the old rule, and asking people to re-approve decisions already taken is
worse than honouring them.

**XP is a ledger plus a counter**, the same hybrid as the review history.
`xp_events` is append-only; `users.xp` is what every request reads and is
incremented **in SQL** — a read-then-write would let two awards clobber each
other. It is deliberately absent from `apply_user`, so a profile save can never
overwrite it.

- The award table in [xp.py](app/domain/entities/xp.py) mirrors the client's
  `progress_rewards.dart` exactly, as does `total_xp_for`. A disagreement shows
  up as a level that changes when the learner switches device.
- **Nothing accepts a client-supplied point total.** The daily goal is derived
  server-side from `daily_deck_activity`, and "pays once a day" is a *partial
  unique index* on `(user_id, action, day)` — an application check would let two
  sessions finishing together both collect.
- Grades pay by `source`: a drill is worth more than a review, and a *wrong*
  drill answer still pays, because turning up to be tested on your weakest words
  is the behaviour worth rewarding.

**Badges have no table and no endpoint.** They are a pure function of
`mastered_count` on `/study/overview` — box 5 across every deck, which is a
different number from `learned_count` (boxes 4 and 5). A derived badge cannot
go stale or disagree with the words.

**`reviewed_count` is the one number the boxes cannot express.** It counts the
words this learner has answered at least once, and it exists because the client's
shuffle exercise ("test everything you know, nothing is scored") may only ask
about words they have actually met — a word that has been written down has been
read, not tested. Neither of the numbers beside it will do: `total_count`
includes cards nobody has answered, and the distribution cannot separate a card
graded `again` from one never seen, since box 1 holds both. It rides on
`DeckBoxTally`, so it is the same grouped query the whole overview is, and it is
gated on `started` like every other figure there — an unstarted card in a
self-paced deck has no progress row, no counter and no place in any exercise.

## Review history

Every press of Again/Hard/Good/Easy appends one immutable row to `word_reviews`.
The card in `words` holds only its *current* state, so without this log a word
reviewed ten times flawlessly and one failed ten times are indistinguishable —
both just read `review_count == 10`. None of it is reconstructible after the
fact, which is why the log exists before the features that will consume it.

- **Hybrid by design.** Immutable events in `word_reviews`; summary counters
  (`lapse_count`, `consecutive_correct`, `first_reviewed_at`, `mastered_at`,
  `last_grade`) updated in place on `words` by
  [`Word.apply_review`](app/domain/entities/word.py). The counters are what the
  product reads — "your hardest words" is `lapse_count / review_count`,
  time-to-mastery is a column subtraction — so **no user-facing request should
  ever aggregate over `word_reviews`**. They ride along on the UPDATE the grade
  already issues, so they cost no extra write. Longer-range analytics belong on
  a rolled-up daily aggregate, not on scans of the raw log.
- **Ordering matters in `grade`.** [`ReviewEvent.from_review`](app/domain/entities/review_event.py)
  must be called *before* `apply_review`; it captures the pre-review box, due
  date and elapsed time that `apply_review` overwrites. The factory exists so
  that requirement lives in one place.
- **Written in the same transaction as the card update** — deliberately unlike
  the lookup cache above. That cache is derived data, so a lost write costs one
  repeat API call; a lost review is gone for good and leaves the log disagreeing
  with `review_count`. A failure here must fail the request.
- **`elapsed_seconds` + `grade` are the point.** They are what a fitted
  scheduler (FSRS and relatives) trains on, and the only reason it will ever be
  possible to replace the fixed ladder in
  [leitner.py](app/domain/services/leitner.py) with a per-learner model.
  Neither is recoverable later, at any price.
- **`ReviewGrade.ordinal` is a frozen wire format.** Grades are stored as
  `smallint`. Those numbers sit in rows that outlive any deploy — never renumber
  them; a new grade takes the next free ordinal.
- **Partitioned by month on `reviewed_at`** (Postgres only; the ORM model can't
  express it and doesn't try, so `create_all` in tests yields a plain table —
  the partitioning contract is covered by
  [test_review_partitioning.py](tests/api/test_review_partitioning.py), which
  runs the real migrations). Partitions do not appear on their own: **`make
  partitions` must run on a schedule.** `make partitions prune=1` drops months
  past `REVIEW_HISTORY_RETENTION_MONTHS` and is destructive, so it is never
  implied by a plain run. `word_reviews_default` is a safety net that must stay
  empty — the script exits non-zero if it isn't, because creating a partition
  overlapping rows stuck there locks and rescans it.
- **This is user data**, unlike the lookup cache. It must never flow into the
  shared `ai_lookup_*` tables, and AI features should be fed *summaries*
  computed server-side, never a raw event stream handed to a provider.
  `ON DELETE CASCADE` from both `users` and `words` means erasure and card
  deletion really erase.

## Production hardening

Four guards in [config.py](app/core/config.py) fire only when
`ENVIRONMENT=production`, so a laptop and the test suite are untouched. They all
exist for the same reason: each failure is **silent**. The app boots, serves
traffic and looks entirely healthy while being wrong, which is the one class of
misconfiguration no amount of monitoring finds.

- **`SECRET_KEY` must be ≥ 32 characters and must not contain "change-me".** It
  signs every access and refresh token *and* peppers every OTP hash
  ([security.py](app/core/security.py)). At its default, anyone reading this
  repository can mint a valid token for any user id — including an admin's —
  without a single request to this server, and nothing downstream looks unusual
  because the signature genuinely verifies. The substring check matters as much
  as the length floor: `.env.example`'s placeholder is 52 characters and would
  pass a length test on its own. 32 is HMAC-SHA256's block size, below which the
  key rather than the algorithm is the weak point. **Rotating it signs every user
  out and invalidates in-flight OTPs** — do it in a quiet window, but do it.
- **`DEBUG` must be false.** `deploy/docker-compose.prod.yml` already pins it for
  api, worker and beat, so this guards that line being edited away or the app
  being run in production outside that compose file.
- **`BACKEND_CORS_ORIGINS` must not contain `*`.** [main.py](app/main.py) mounts
  CORSMiddleware with `allow_credentials=True`, and Starlette answers a wildcard
  by echoing back whatever `Origin` it was sent once credentials are in play — so
  `*` is not "anonymous", it is "every origin, with the caller's credentials".
  Bearer tokens make today's exposure small; the guard exists because the day
  anything moves to a cookie, nothing else would notice.
- The pre-existing `OTP_FIXED_CODE` and `GOOGLE_VERIFIER` guards are the same
  shape and the reason this pattern was already here.

**Ordering is part of the contract.** These run in definition order, ahead of the
older guards, so a test asserting on one of them must name its own field —
`tests/unit/test_config.py` constructs `Settings` directly for the negative cases
and uses the `production_settings()` helper for the positive ones, precisely so a
test can never pass on a different validator's message.

### Under load: two session rules

Both were found by load-testing, and neither shows in a test that sends one
request at a time. Audit, k6 suite and playbook: [load-testing.md](docs/load-testing.md).

- **The session commits before the response is sent** — `SessionDep` is
  `Depends(get_session, scope="function")`. At FastAPI's default scope the
  commit ran *after* the response: a client was told 201 for a deck the next
  request 404'd, or for a row whose commit then failed.
  `test_session_commit_order.py` pins the order.
- **No pooled connection is held across an AI call.** The provider at the
  bottom of the lookup chain, and the reader's translator, are wrapped in
  `ConnectionReleasingAIService`, which commits the request's session before
  each call — the deck builder's "no transaction across the network" rule, now
  on the request path. Without it a burst of cold lookups emptied the pool and
  stalled every route. The wrapper needs the session to be **idle** while the
  call runs, which is why the reader's explainer is not wrapped (it runs beside
  the lookup task) and `ReaderService` reads its sentence memo before that task
  starts and writes it after, releasing explicitly in between.
  `test_ai_connection_release.py` (Postgres) fails if it regresses.

### The docs surface is off in production

`EXPOSE_DOCS` gates Swagger UI, ReDoc and `openapi.json` together; unset it
follows `ENVIRONMENT`, so production is off and everything else is on.

- **This is not a security boundary and must never be treated as one.**
  Authorization is per-route (`CurrentAdmin`, `DeckAccess`) and stays the only
  thing that matters. What this removes is a complete machine-readable map of
  every route, parameter and enum — the exact input format automated scanners
  consume — plus a live "Try it out" console pointed at real user data on the
  production origin, and a CDN-loaded bundle served from it. Recon cost, not
  exploitability.
- **All three URLs, not two.** `redoc_url` defaults to `/redoc` in FastAPI, so
  leaving it unset published a second docs UI that nothing in `main.py`
  mentioned. `openapi_url` is load-bearing: disabling it while leaving `docs_url`
  on renders Swagger as a broken empty page rather than a 404, which reads as an
  outage.
- **A staging box should set `EXPOSE_DOCS=true`.** Turning docs off in production
  is only cheap if client developers have a live, current place to read them;
  without that they end up reading source, and this becomes a tax rather than a
  control.
- `tests/unit/test_app_docs.py` drives real HTTP rather than reading
  `app.routes`, which does not flatten included routers in this FastAPI version.

### Response headers are set at the edge

The API site in [deploy/Caddyfile](deploy/Caddyfile) sets HSTS, `nosniff`,
`X-Frame-Options`/`frame-ancestors`, `Referrer-Policy` and strips `Server`. It
had none of these; the PWA block below it did, and that block is **mirrored from
vocably-mobile's `Caddyfile.web` — edit it there**, not here.

HSTS is deliberately `max-age=31536000` with **no `includeSubDomains` and no
`preload`**: both are effectively irreversible for a year of cached browser
state, and this file cannot know whether `{$DOMAIN}` is an apex that also covers
the PWA and admin hosts. Add them once that is checked.

## Background tasks (Celery)

A second entry point into the same codebase, alongside the FastAPI app. Tasks are
adapters exactly as routers are: unpack a message, call the application layer,
translate the outcome. Domain and application code stays unaware Celery exists.

- **Two processes.** `make worker` executes tasks and scales freely;
  `make beat` emits scheduled ones and **must never exceed one replica** — beat
  is a clock, and two of them make every scheduled task fire twice.
- **Redis is the broker**, `redis://redis:6379/0` in compose. No result backend
  by default (`CELERY_RESULT_BACKEND=""`): nothing reads these tasks' return
  values, and storing them would grow Redis forever. Set it when something does.
- **Register new task modules in `TASK_MODULES`**
  ([celery_app.py](app/tasks/celery_app.py)). A task outside that list is never
  imported, and beat scheduling it fails with "unregistered task" only when it
  first fires.
- **Queues split by what would be blocked**, not by feature: `maintenance` is
  small and latency-sensitive, `ai` is slow, external and bursty. Sharing one
  queue is how a backlog of AI work silently stops partition maintenance.
  Routing is by task-name prefix (`vocably.ai.*` → `ai`), so **name AI tasks
  `vocably.ai.<something>`** or they land on the default queue.
- **Every process-wide async client must be registered in `app/tasks/runtime.py`**
  (`_POOLED_FACTORIES`). `asyncio.run` gives each task a fresh event loop, and
  Redis/HTTP pools bind to the loop that opened them exactly as asyncpg does.
  The database fails loudly when that breaks; the others do not — every call
  through them is best-effort, so a dead-loop `RuntimeError` is caught, logged at
  INFO, and degrades to "no cache" or, for the dictionary, "no dictionary at
  all". That silently drops a deck build off the grounded path onto full
  generation. It was found in production, not in review.
- **`run_async` is mandatory for async work in a task**
  ([runtime.py](app/tasks/runtime.py)). Celery workers are synchronous; this
  codebase is not. `asyncio.run` builds a new event loop per call while the
  SQLAlchemy engine is process-global and its pooled asyncpg connections belong
  to the loop that opened them — so the helper disposes the engine after every
  run. Calling `asyncio.run` directly instead makes the *second* task in a
  worker pick up a connection tied to a dead loop, which surfaces as random,
  very hard to trace database flakiness.
- **`task_acks_late` is on**, so a worker killed mid-task (deploy, OOM, spot
  reclaim) has its work redelivered rather than dropped. The price is that
  **every task must be safe to run twice.**
- Scheduled entries carry `expires`, so a worker returning from a long outage
  drops the missed runs instead of replaying them all at once.

### Scheduled work

`vocably.maintenance.review_partitions` runs daily at
`REVIEW_HISTORY_MAINTENANCE_HOUR` (UTC, default 03:00) and calls the same
`maintain()` as `make partitions` — one implementation, so the cron job and an
operator at a terminal cannot drift apart.

**It does not prune by default.** `REVIEW_HISTORY_AUTO_PRUNE=false` means
expired partitions are reported in the logs and never dropped. Turning it on
makes a background job delete learners' history irreversibly, which should be a
deliberate retention policy, not a side effect of installing a scheduler.

`vocably.ai.backfill_phonetics` runs daily at `PHONETIC_BACKFILL_HOUR` (UTC,
default 04:00) on the **AI queue**, and looks up `PHONETIC_BACKFILL_BATCH_SIZE`
terms per run. Deliberately not the maintenance hour and not the maintenance
queue: it makes hundreds of outbound requests, and a backlog of those must not
delay a partition. It does nothing while `DICTIONARY_ENABLED` is off — see
[Phonetics on the card](#phonetics-on-the-card) for why the batch is bounded and
the ordering is random.

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- For codebase questions, first run `graphify query "<question>"` when graphify-out/graph.json exists. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).

## The lexicon, and pre-built decks

Two new things, and the distinction between them is the one worth protecting.

**The lexicon is durable shared knowledge about a word**; the lookup cache above
it is a disposable record of requests. They are not the same table and must not
be merged:

| | `ai_lookup_entries` (cache) | `lexemes` / `lexeme_senses` (lexicon) |
|---|---|---|
| Keyed by | prompt version + language + age + input | the lemma |
| A prompt bump | retires it, by design | marks it stale, deletes nothing |
| Per-sense id | none — an opaque blob | stable, and a deck card points at one |
| Failure | best-effort, a miss | best-effort on read, durable once written |

Both are impersonal: **no `user_id` reaches either**, and a learner's edits to
their card go to `words` and never come back. What is new is permanence — a
published deck references a sense, so senses outlive the prompt that wrote them.

### Composition order is the whole design

```
AIStudioService
  └─ CachingAIService      # request-shaped, keyed by prompt version
      └─ LexiconAIService  # term-shaped, durable, survives a prompt bump
          └─ GroundedAIService
              └─ FailoverAIService   # only when AI_FALLBACK_PROVIDERS is set
                  └─ provider(s)
```

The cache is **outside** so repeats cost one indexed read. The lexicon is
**inside** so it answers what the cache cannot — which, the day `PROMPT_VERSION`
is bumped, is every request. Swap the two and a prompt edit re-buys the entire
corpus. `tests/api/test_lexicon.py::test_a_prompt_version_bump_costs_nothing_for_a_word_already_known`
is the test that fails if anyone does.

`app/infrastructure/ai/factory.py` builds this chain, and **both** the API and
the deck-build worker call `lookup_chain()`. A builder with a private path to
the provider would stop reusing what learners already paid for, and the reuse
ratio reported on every job would become a lie.

**`AI_BUILD_PROVIDER` refines that rule; it does not break it.** A build may use
a *different gateway at the bottom* of the same chain — `tabitoken` and
`agentrouter` carry frontier Claude models and nothing cheap, and a published
course deck is written once and read by everyone who saves it, so it is worth a
slower, better model than an interactive lookup behind a spinner. What must not
change is the chain above it: builds still go through the same cache and the
same lexicon, which is what keeps the reuse honest. `build_ai_provider()` and
`grounded_build_provider()` are the build-side twins of `raw_ai_provider()` and
`grounded_ai_provider()`; unset, they *are* those functions, so a laptop and the
test suite need no extra configuration.

The corollary is worth knowing before configuring it: a word already in the
cache or the lexicon is served from there, so the build model writes only the
words nobody has looked up yet. A deck is therefore not uniformly written by one
model. That is the intended trade — the alternative re-buys the corpus per deck
— and `deck_build_items` records which strategy and gateway wrote each item.
`AI_BUILD_DEADLINE_SECONDS` is 300 rather than the request path's 45: nobody is
watching a spinner, and a stalled batch is redelivered by Celery.

### Senses, and the translation split

`lexeme_senses` holds the English half — definition, example, part of speech, and
the `context` chip. `lexeme_sense_translations` holds the learner-facing headline,
one row per language. That split is a cost decision: adding a second native
language re-buys short headlines, not the corpus. `LexiconService.record` writes
both halves and **tops up translations on senses it already holds**.

- `sense_key` is `slug(part_of_speech):slug(context)`, derived rather than
  random, because enrichment must answer "do we have this one?" without an AI
  call. `UNIQUE (lexeme_id, sense_key, register)` makes a duplicate write a no-op.
- **Positions are never renumbered.** A published deck may point at position 2.
- Max 4 senses is a product cap enforced in `LexiconService`, not a constraint —
  a constraint would fail an enrichment write nothing could recover from.
  It caps what a lookup *shows*. Enrichment may store up to 8, past the four a
  learner sees, or a common word ("pitch", "ring") could never gain the sense a
  topic deck needs.
- `lexemes.phonetic` keeps the `NULL` vs `""` distinction from `words.phonetic`,
  for the same reason: without it the backfill re-asks permanent misses forever.

### Deck templates live in git, not the database

`content/decks/<slug>/{deck.yaml,words.yaml}`. A word list arrives as a **pull
request**, so ordering, lesson boundaries and sense pins are read by a human
before a token is spent. **The order is the product** for a course, so structure
is *asserted* (`expected_units`, `expected_words`, `words_per_unit`) and the
validator refuses a file that disagrees — a list that silently lost an entry is
otherwise invisible until a learner notices Lesson 12 has eleven words.

For copyrighted collections the pipeline stores **the headword list and lesson
boundaries only**, plus a `source.rights` note. There is deliberately no field in
which a source's definition or example could be pasted; a `hint` over 200
characters is refused for exactly that reason.

### Building

```
make deck-validate  slug=…   # offline, free
make deck-plan      slug=…   # writes deck + units + plan, spends nothing
make deck-build     job=…    # spends (queue=1 hands it to Celery instead)
make deck-sync-meta slug=…   # re-applies presentation to a built deck, free
```

- **The plan is rows.** `deck_build_items`, written once, `UNIQUE (job_id,
  position)`. Building is a *state transition*, never an insert, which is what
  makes `task_acks_late` redelivery harmless and resume a matter of re-running.
- **Claims commit before any provider call**, and results commit after. No
  transaction is ever held open across the network — under a 500-word build that
  is how the connection pool dies.
- **`vocably.ai.build_deck` re-queues itself** rather than fanning out. Chords
  need a result backend and `CELERY_RESULT_BACKEND` is empty by design; the item
  table is a better coordinator anyway, and batch size × worker concurrency *is*
  the rate limit.
- **Failure is per item, until it isn't.** Three attempts with 2/4/8-minute
  backoff computed on the row, then `failed`, and the job ends `PARTIAL` — 501 good cards and three
  holes is worth reviewing, not restarting. `reset_failed` retries just those.
- **A job carries its own `category` and `strategies`**, copied at plan time. The
  template file is never re-read mid-build: the plan is already in the database
  and must stay buildable if the file moves.
- **`content_version` is pinned at plan time**, so a deploy that bumps a prompt at
  word 300 of 504 cannot write the two halves under different prompts.
- **A template is read once, at plan time** — so editing a description in git is
  invisible to a deck built last month, and rebuilding to fix a sentence would
  re-buy five hundred cards. `deck-sync-meta` closes exactly that gap and
  nothing more: name, hue, icon, category and the two descriptions, found
  through the template's latest build job. It touches no word, no unit and no
  job, and above all **not `is_public`** — which is what makes it safe to run
  against a live deck, and why it uses `set_listing_metadata` rather than
  `set_published` (that one asserts publication state and would unpublish the
  deck it was asked to reword).

### The logo on a pre-built deck

`decks.icon` is a slug, and `GET /api/v1/deck-logos` says what to draw for it,
in place of the deck's initial. Every deck in Explore drawing the same coloured
letter is right for a deck a learner made and wrong for a course: "5" is what
"504 Essential Words" reduces to, and a catalogue of anonymous squares reads as
a list of strangers' folders.

- **The catalogue is in git, beside the templates** —
  `content/deck-logos/logos.yaml` maps a slug to a `label` ("504", "IELTS", at
  most six characters) or a `glyph` (a one-colour `.svg` in that directory). A
  new deck's logo is a line there in the same pull request as its template, and
  it reaches every device with the deploy. It used to be code in the client, so
  a new deck drew an initial on Android until somebody cut a release.
- **One document, never one image per deck.** The badge is a fixed square that
  must be right on the first frame, and a network image arrives late. So the
  whole catalogue is one small response — labels as text, glyphs as inline SVG
  — which a client keeps from its last launch and draws from memory. That is
  the first-frame argument that once ruled out a URL, kept; what changed is
  where the drawing instructions live.
- **A slug, still not a URL.** The deck payloads are unchanged: `icon` is the
  key, the catalogue is the lookup. A copy carries the slug like `hue`, so it
  needs no second column, and `deck-sync-meta` needs no new field.
- **The client tints a glyph; the file's own colours are ignored.** That is
  what keeps a logo on the deck's hue in light and dark. A glyph is therefore
  one colour, by contract.
- **A glyph is markup a client renders, so it is checked at load**
  ([deck_logo_catalog.py](app/infrastructure/templates/deck_logo_catalog.py)):
  one `<svg>`, square viewBox, at most 4 KB, and no script, style, handler or
  reference of any kind. A catalogue that fails is a failing test, not a 500 —
  `test_deck_logos.py` loads the shipped one.
- **Public and cacheable.** No session: it is the same for everyone and a
  client fetches it at launch. `Cache-Control: public, max-age=3600` plus an
  `ETag` over the content, so the re-check is a 304.
- **An unknown slug is not an error.** A slug with no entry draws the initial,
  and `deck-validate` warns about it — nearly always a typo. Clients older than
  the endpoint still draw the logos they shipped with.
- Set from the template at plan time, or by `deck-sync-meta` for a deck already
  built. Empty for every deck a learner built.

**A pre-built deck's description must fit one line.** The Explore card is a
fixed box and reserves exactly two lines for it: a longer description is
truncated, never given more room, so that a column of cards is a grid rather
than a ragged stack and saving one deck does not shuffle the ones below it.
Write the copy to that budget — the client will not.

### Sense selection, and why review is short

Deterministic, ordered, first match wins, and **no AI call is made to rank
senses**: `explicit` (a template pin) → `hint` (token overlap against a gloss) →
`category` (a hand-written prior per deck category) → `first`. Every item records
which strategy chose and how well it scored, and the admin review queue is
exactly "failed, flagged, or chosen by a strategy that guesses". On a good build
that is a few dozen rows out of five hundred, which is the difference between
review happening and not.

Enrichment fires when the deck **asked for a sense and did not get it** — not
only when nothing was selectable, because with `first` in the chain something
always is. It is capped at **one answered call per item**
(`deck_build_items.enriched`; a gateway that never answered does not spend it, or
the retry would quietly write the everyday sense), appends only, and returning
nothing is a correct answer. The model may also **name a stored sense** the hint's
wording failed to match, by copying its label. Either way its pick is recorded as
`ai` and stays in the review queue.

An admin's override (`PATCH /admin/build-items/{id}/sense`) rewrites the card in
the same request. The job is finished by then, so nothing would run it later.

### Pronunciation on a built deck

`DICTIONARY_ENABLED` used to gate two unrelated decisions: whether cards are
*worded* from a dictionary (grounding — a product choice that changes what every
learner reads) and whether the app may look up an IPA at all. **`PHONETICS_ENABLED`
separates them.** Turning it on lets a deck carry pronunciation without
re-wording a single card; `DICTIONARY_ENABLED` implies it, since the grounded
path already fetches the entry an IPA comes from.

The build fills `lexemes.phonetic` inline rather than leaving it to the nightly
backfill — the lookup is free, ~27 ms, and Redis-cached across every learner, and
the alternative is publishing a deck with no pronunciation and filling it in days
later. Everything else is carried over from `words.phonetic` unchanged: a model
is **never** asked for a transcription, `NULL` and `""` stay different, and a
miss and an outage both leave `NULL` so one bad afternoon cannot permanently
silence a set of cards.

### A deck's language

A template may say `language: es` or `language: de` (ISO 639-1; default `en`,
anything else refused). Planning writes it to `decks.language` and
`deck_build_jobs.language`, an Explore copy carries it, and `DeckOut`, the deck
list, `PublicDeckOut` and the public preview report it as `language`. The
headwords are in that language; definitions stay English and the headline stays
the learner's native language.

A non-English job sets `LearnerContext.term_language`, and everything that
depends on the term's language reads it:

- **The lexicon partition.** `lexemes` is unique on `(language, lemma)`, so
  German "Gift" (poison) and Spanish "once" (eleven) never reuse the English
  lexeme. `LexiconAIService` and `DeckBuildService` pass it to `find`/`record`.
- **The prompt.** One line in the lookup *user* turn names the language and
  asks for the spelling as given (`prompts.term_language_note`, both adapters).
  A bare "gift" is otherwise detected as English.
- **The cache key.** `LookupCacheKey.term_language` joins the digest when set, or
  a build's Spanish "once" would be served to someone typing the English word.
- **Grounding, IPA and enrichment are skipped.** The dictionary is English, so it
  would ground "pan" in the English word and give it English IPA; the nightly
  backfill only lists and writes words in `en` decks. The enrichment prompt is
  written for English, so a non-English pick it would have topped up goes to
  review. A non-English card's `phonetic` stays NULL.
- **The card front is the template's spelling**, so "der Hund" keeps its article
  and capital whatever the model's `term` was.

**English stays byte-identical, and that is the constraint, not a nicety.**
`None` and `"en"` add no prompt line, no digest component and no lexicon
partition, so `PROMPT_VERSION` did not move and every cached card, lexeme and
built deck is still a hit. `tests/unit/test_term_language.py` pins an English
digest computed before the feature existed; if it moves, every English cache row
is orphaned. A new language means an entry in `DECK_LANGUAGES` and
`TERM_LANGUAGE_NAMES`, nothing else.

### Publishing is still a separate, deliberate act

Nothing in this pipeline sets `decks.is_public`. A build creates a private deck
and leaves it private; `PATCH /admin/decks/{id}/publish` is the only thing that
puts it in Explore. That is what makes a half-built deck invisible by
construction rather than by vigilance.

That route is **idempotent and goes both ways**: the same call with `is_public`
false takes a deck back out and clears `published_at`, so removal is not a
second endpoint. Re-publishing a live deck is a no-op that refreshes the
listing fields, which is what lets an admin fix a category or description
without a conflict — hence no 409 for "already published".

**`decks.is_public` is the only answer to "is this deck in Explore?"** The build
job's state is not: `DeckBuildState` tracks a build's lifecycle and deliberately
never tracks visibility, which is why `PUBLISHED` is set by nothing. Read the
flag through `DeckDiscoveryRepository.publication_of`, which — unlike
`get_public` — answers for a *private* deck instead of conflating it with one
that does not exist. `GET /admin/builds/{id}` carries it as `deckIsPublic` /
`deckPublishedAt` so the dashboard can offer "remove from Explore" for a live
deck rather than a second publish that would mean nothing.

Official decks are owned by a system account (`CONTENT_OWNER_PHONE`), created on
first plan. It is never a person and must never be pointed at account deletion.

### Regeneration is always explicit

A prompt bump costs nothing and changes nothing: the cache retires, the lexicon
reports `stale` on `/admin/lexicon/stats`, and no job is enqueued. Cards already
written hold their own copy of the text — deliberately, because a learner may
edit theirs — so `words.lexeme_sense_id` is provenance for an opt-in refresh, not
a live read path.

### Single-flight is money, never correctness

Concurrent generation of one word is deduplicated by a Redis `SET NX` lease.
Correctness comes from the lexicon's unique constraints, so this can only waste a
call. It is therefore **disabled for the whole process after its first failure**:
a refused connection costs real latency on every word (measured at ~11s/word with
Redis down), and a command cancelled by its timeout can leave a pooled connection
that blocks the next caller indefinitely. `pg_advisory_xact_lock` was rejected —
it would hold a database connection for the whole provider call.

## The reader

Public-domain books, read chapter by chapter, with every word one tap from its
meaning in the sentence it appears in. `GET /books`, `GET /books/{id}`,
`GET /books/{id}/chapters/{chapter_id}`, `POST /reader/lookup-word`,
`POST /reader/translate-paragraph`, `POST|GET|DELETE /reader/progress`. The full
design, and the live evaluation of its prompts, is in
[reader-module-design.md](docs/reader-module-design.md); the two decisions that
are hard to reverse are ADRs [0001](docs/adr/0001-the-reader-reads-the-lexicon.md)
and [0002](docs/adr/0002-blocks-and-character-offsets.md).

**There is no vocabulary table of the reader's own, and there must never be.**
A tap goes through the *flashcard* lookup chain — `lookup_chain()`, the same
cache and lexicon — with the **lemma alone**, so a word tapped in a book is free
to every flashcard lookup and deck build and the reverse, and the tap's
`lookup_id` is the one `/ai/lookup` returns and `/ai/feedback` rates. The
sentence never reaches that chain: shared, impersonal senses are a fact about a
word, never about one learner's paragraph — the rule that keeps `interests` out
of the cache key. Lemmatising is offline (simplemma), never a model, and a
lemma that finds nothing gets one retry with what was tapped.

**What the word means here is asked alongside the lookup, not after it.** The
model is asked "what does this word mean in this sentence" — a question that
needs no sense list, so it starts the moment the tap arrives and a cold word
costs one round trip instead of two. A lookup that answers from cache inside
`WARM_LOOKUP_WAIT_SECONDS` is waited for first, and then a one-sense word
(`only`) or a decisive sentence (`overlap`,
[contextual_sense.py](app/domain/services/contextual_sense.py)) costs no call.
The answer is matched to a stored sense by definition overlap in both
directions (`matched`) or shown as itself (`contextual`); `first` means no
sentence or no model, never a 502. It is memoised per word, sentence and
language, kept durably in `sentence_meanings` for a book's sentence, and
**never written into the lexicon**: a fact about one sentence is not a fact
about the word. The reader shows that one meaning and never lists the other
senses; they stay in `lookup` for the flashcard features. Publishing a book
queues `vocably.ai.warm_book`, which looks every lemma of it up in the
background, so no tap in it waits for a cold lookup.

**Book text is blocks under chapters, and a published book's text is
immutable.** A tap is `(block_id, char_start, char_end)` against the block's
canonical text (NFC, invisible characters removed, whitespace collapsed — one
function, `canonical_text`), so offsets mean the same word forever. Pages are
the client's, never stored. Re-ingesting a *published* book with different text
is refused with 409, because reading positions point at its block ids; unpublish
first, or ingest the new edition separately.

**Ingest never publishes.** `make book-ingest source=… ref=…` (or the admin
route, which queues `vocably.books.ingest` on the **default** queue — no tokens,
not on a clock) stores a book private and prints its chapter list; publishing is
the deliberate act, and is refused while a book states no rights. The Gutenberg
parser is heuristic (markers, repeated heading level, drop-cap alt text,
captions), which is exactly why a human reads the chapter list first. Prefer
Standard Ebooks where an edition exists: semantic markup, no heuristics.
Uploads are an operator command, never an API call. `ebooklib` is AGPL-3.0 and
deliberately not used.

**The Redis tier is money and latency, never correctness** —
[reader_hot_cache.py](app/infrastructure/ai/reader_hot_cache.py), database 4.
Every command is bounded at one second and **the first failure turns it off for
the process**, as `SingleFlight` does. Off, it costs a Postgres read per tap for
lookups but **a model call per new sentence** for the meaning memo (measured
~3 s, against ~0 s with Redis). So `READER_REDIS_URL` must name the real Redis
in every compose service; unset it defaults to localhost, which in a container
is nothing. That was found by running the reader end to end, not by a test.

**A paragraph translation is shared only if its text is a stored block.**
`passage_translations` is keyed by `(text hash, target language,
READER_PROMPT_VERSION)` and carries no user id. Free text is never stored — it
might be the learner's own — and is logged only as a fingerprint salted with the
user id, which is how "do repeats justify a per-user cache?" gets answered.
Clients should send `block_id`: book text sent as free text still hits the
cache, but loses the previous paragraph as context. A translation is given the
source's line layout deterministically (`match_layout`), because one gateway
added a blank line to verse despite the prompt.

**Bump `READER_PROMPT_VERSION` with any change to either reader prompt**
([reader_prompts.py](app/infrastructure/ai/reader_prompts.py)). It is part of
both caches' keys; `PROMPT_VERSION` is untouched, because the reader never
changes how a word is defined.

**`book_progress` is the module's only user data** — one row per learner and
book, last writer wins (a learner may go back), cascading with the user.
`percent` is computed here from stored word counts, including the share of the
current block read, and never accepted from a client. The shelf hides a book
taken out of the library.

`tests/infrastructure/test_epub_parser.py` builds synthetic EPUBs
(`tests/epub_builder.py`) for each parser rule; `tests/api/test_reader.py`,
`test_reader_service.py`, `test_book_repository.py`, `test_book_ingest.py` and
`test_admin_books.py` hold the rest. The suite disables the Redis tier
(`_no_reader_hot_cache`), because its entries outlive a test.

