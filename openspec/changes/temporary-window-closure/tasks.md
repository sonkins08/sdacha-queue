## 1. Owner decision
- [ ] 1.1 Answer O-1..O-10 in `proposal.md`
- [ ] 1.2 Add the clause to the reglament (new active edition) or an owner decision D-NN to `docs/product/owner-decisions.md`

## 2. Specification and contract
- [ ] 2.1 Delta specs for `windows` (and `booking` if O-2 or O-3 touches booking) with close, reopen and refusal scenarios, citing the new clause or D-NN; remove `skip_specs: true` from `.openspec.yaml` once the delta exists
- [ ] 2.2 `api/openapi.yaml`: `Window` shape, close/reopen operations, the new `ErrorCode` and its basis, version bump
- [ ] 2.3 Regenerate models and client: `sh backend/scripts/gen.sh`, `cd frontend && npm run gen`

## 3. Design
- [ ] 3.1 `design/state-map.md`: rows for the closed window, its slots, the refusal and the reason text (the gaps are listed in §7)
- [ ] 3.2 `design/DESIGN.md`, `design/screens/student.html` and `teacher-day.html` if a new variant or label is needed

## 4. Implementation and tests
- [ ] 4.1 Red scenario tests first; rules in `backend/app/rules.py` shared by POST and the `Slot.bookable` flag
- [ ] 4.2 Frontend `frontend/src/view.ts` per state-map rows; unit tests
- [ ] 4.3 Help pages and `tools/ai/docs_check.py`
- [ ] 4.4 Mutation or manual boundary check of the check order and reopen; all checks from `AGENTS.md`
