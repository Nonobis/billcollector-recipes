# New or changed recipe

## Referenced issue

<!-- The BillCollector issue this recipe addresses (provider request, bug,
     or feature). Shared recipe-contract changes (a new reserved method, a
     schema change) must be agreed in the issue before code. -->

## Intended behavior + verification

<!-- What the recipe does, per step: which documents are downloaded, from
     which portal state, for which account scope. How you verified the
     intended behavior on the live portal (a successful run, see below). -->

## Proof shipped

- [ ] Local gate run against the current engine, output included:
      `PYTHONPATH=<engine>/apps python tools/validate_catalog.py --root <this repo>`
      (the same script CI runs) — exits 0.
- [ ] One successful live run against the real portal, output included:
      exit code 0 and the expected download count (files + sizes, or the
      run log's download lines).
- [ ] New provider: the live-run evidence above is the acceptance proof
      (there is no mock portal for new providers).

## Run evidence

Two trailers in the PR body (or a commit message) make the attestation;
the `pr-evidence-gate` check binds the claim to the recipe file bytes
changed in this PR:

    Verified-At: 2026-12-25 10:00:00
    Verified-Recipe-Sha256: <sha256 of the recipe file bytes the run used>

- **Contribute → Push** (Mode A, or the Mode B PR summary) writes both
  trailers from the verified run — paste the generated PR summary as-is.
- **Hand-written PR:** add the two lines yourself, with the sha256 of the
  exact recipe file bytes the verified run used.
- **No verified run:** leave both lines out (do not guess a sha) — the PR
  then reports `unverified`, and the maintainer spot-checks an install of
  the recipe against a development build before merging.

## Closed-surface declaration

- [ ] No method outside the engine's closed safety surface is used (the
      current allowlist is `recipe-pw-schema.yaml`'s `playwrightMethod`
      enum + the reserved methods with their own contracts: `login`,
      `wait_user`, `expect_download`, `click_until_absent`, `download_all`,
      `replacement_calendar`, `bourse_direct`).
- [ ] No raw JavaScript: no `evaluate` (or any other JS-carrying call)
      anywhere in the recipe. A step that needs JS is a contract change —
      raise it in the issue first, do not ship a workaround.
- [ ] `press` sends only `Enter` or `Tab`.
- [ ] Locator targets do not name dangerous controls (pay/transfer/
      delete and the DE/FR equivalents, word-boundary matched).

## index.json entry

- [ ] Entry present (or updated) with all fields: `service`, `name`,
      `description`, `sha256` (of the recipe file bytes), `version`
      (bumped on change), `origin` (`community` / `maintainer`),
      `updated` (date), `source` (issue/PR URL).
- [ ] `sha256` matches the file bytes (CI re-checks it).

## Process

- [ ] AI assistance disclosed (what was written or reviewed by an AI tool).
- [ ] No secrets in the recipe, tests, or artifacts (no credentials, no
      personal data, no vault items) — account-specific values come from
      the vault at run time.
