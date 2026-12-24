---
name: rule-change
description: How to change a booking or cancellation rule in Sdacha Queue — from a REG-QUEUE-2 clause to code, contract and tests.
triggers:
  - the task changes a booking, cancellation or attendance rule
  - a threshold, refusal code or check order changes in backend/app/rules.py
  - a change to api/openapi.yaml that follows from a reglament clause
checks:
  - python3 tools/check_refs.py
  - npx -y @fission-ai/openspec@2.2.0 validate --all --strict
  - npx -y @redocly/cli@2.85.0 lint api/openapi.yaml
  - cd backend && uv run pytest -q
  - docker run --rm -v "$PWD:/w" -w /w tufin/oasdiff breaking base-openapi.yaml api/openapi.yaml --fail-on ERR
---

# Skill: change a booking rule

## Input

- A clause of the reglament edition in force (`docs/reglament/REG-QUEUE-2.md`, §N.M) or an owner
  decision D-NN from `docs/product/owner-decisions.md`.
- The change spec in `openspec/changes/<id>/`: proposal, spec delta, tasks.
- If there is no clause in the edition in force and no D-NN yet (the issue is labelled
  `needs-reglament-change`), only `openspec/changes/<id>/proposal.md` is written: what is known,
  the options and the numbered questions for the owner. Do not interpret the rule yourself, do not
  cite a draft edition (`REG-QUEUE-3`) as a norm, and do not write a spec delta or code yet.
  Continue with this skill after the owner adds a clause or a D-NN.

## Change

- `backend/app/rules.py` — pure rule functions, no database and no clock;
- `backend/tests/test_boundaries.py` — threshold boundaries;
- `design/state-map.md` — a new state row for each new API field or error code before the frontend
  uses it;
- `api/openapi.yaml` — response shape, refusal code, contract version;
- `frontend/src/view.ts` — a state row per `design/state-map.md`.

## Do not change

- `backend/app/generated/models.py` and `frontend/src/api/schema.d.ts` — generated from the
  contract: `sh backend/scripts/gen.sh` and `npm run gen` in `frontend/`.
- `docs/reglament/**` — the owner changes the reglament.
- Expectations of already written tests.

## Steps

1. Take the reglament edition in force by metadata (`status: active`, `effective_from`), not by the
   highest number: `REG-QUEUE-3` is a draft.
2. Write a given → when → then scenario into the OpenSpec change and cite the reglament clause or
   the D-NN.
3. A new refusal code appeared — add it to the contract's `ErrorCode` with the clause it rests on
   and map it in `design/state-map.md`; the scenario for it lives in the change delta until the
   change is archived. Order of edits: spec → design/state-map.md → contract → code.
4. Fix the rule in `backend/app/rules.py`. One function decides, and both the POST and the
   availability flags call it (see `booking_block`), so the flag in GET and the POST response never
   disagree at the same moment.
5. Put the threshold boundary in `backend/tests/test_boundaries.py`: three cases — a second before
   the threshold, exactly at it, a second after. Example: `LEAD_CASES = [(7201, 201), (7200, 201),
   (7199, 409)]`.
6. If the visible slot state changes, fix the state row in `frontend/src/view.ts` per
   `design/state-map.md`.

## Never

- Edit a test expectation to get a green run.
- Change the reglament to fit the code.
- Interpret a disputable rule yourself: stop and ask the owner.
- Cite a draft reglament clause or invent a §N.M / D-NN reference to fill the gap.
- Hand-edit generated files.
- Say «done» until every command in `checks` has passed.
