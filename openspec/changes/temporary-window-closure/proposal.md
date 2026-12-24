# temporary-window-closure - close booking for a window temporarily, with a reason

> Proposal only, not implemented. The scenario has no rule in the reglament in force REG-QUEUE-2
> and no owner decision D-NN covers it. The questions below go to the product owner before a spec
> delta, the contract or code is written.

## Why

A teacher needs to close booking for a window for a while, state why, and later open booking for
it again ("Booking closed"). The reglament in force knows only two states of a window: booking is
open immediately after the window is published (REG-QUEUE-2 §2.4), and the whole window is
cancelled together with all active bookings (REG-QUEUE-2 §2.5). A temporary closure is neither:
the window stays scheduled, and whether its active bookings survive is a question for the owner
(O-2). REG-QUEUE-3 is a draft (waiting list, 1-hour cancellation, no-show expiry); it does not
cover this scenario either.

The current contract and design cannot express the state:

- `Window.status` is `open | cancelled` and `Window` has no reason field (`api/openapi.yaml`).
- `Slot.blockReason` has no code for a closed window; the existing codes are `NO_SHOW_LIMIT`,
  `WINDOW_CANCELLED`, `SLOT_TAKEN`, `TOO_LATE` and `FORBIDDEN`.
- `design/state-map.md` §1 maps every free slot with `bookable = false` to the `closed` variant
  with the legend "Less than 2 hours to the start"; that legend would be wrong for this scenario.
- `design/screens/student.html` already labels the 2-hour `closed` slot "Booking closed", so the
  wording of the new state must be separated from it (O-8).

## What is known from the task

- a user with the right closes booking for one window temporarily and gives a reason;
- while the window is closed, booking a slot of that window is not possible;
- the closure is temporary: the window can be opened for booking again (or the closure is
  time-bounded - O-4).

Everything else below is open.

## Options for the contract shape

The owner's answer decides; the options show the trade-offs.

1. **A window state.** `Window.status` becomes `open | closed | cancelled`; `Window` gets
   `closedReason: string | null`. Operations: `POST /api/windows/{windowId}/close` and
   `POST /api/windows/{windowId}/reopen` (or one `PATCH /api/windows/{windowId}`).
   `cancelled` stays terminal. The state is visible to every client in one field.
2. **A closure flag.** `Window.bookingClosed: boolean` and `bookingClosedReason: string | null`
   while `status` stays `open | cancelled`. Closing does not touch window state or the day
   schedule; it is orthogonal to cancellation. More fields, but no third state in every switch.
3. **A time-bounded closure.** `closedUntil: date-time | null` (and maybe `closedFrom`) if the
   owner wants the system to reopen booking automatically. This is the largest contract and
   rules change; it needs the moment-of-check rule (REG-QUEUE-2 §1.2).

A new refusal code is needed in `ErrorCode` (for example `WINDOW_CLOSED` - the exact name is O-5)
so `Slot.blockReason`, the booking refusal and `design/state-map.md` can tell a temporary closure
from `WINDOW_CANCELLED` (§2.5) and `TOO_LATE` (§3.4).

## Open questions for the owner

- **O-1. Who may close and reopen?** A teacher only (like opening a window, §2.1, and cancelling
  a window, §2.5; D-07 says an assistant cannot open a window), or the window host as well (the
  host may cancel a booking, §4.3)?
- **O-2. What happens to active bookings in the window?** They stay active (only new bookings are
  blocked) or are cancelled with the reason (like §2.5)? If they stay active, may a student
  cancel on their own while the window is closed, and can attendance still be marked?
- **O-3. Does the closure block a teacher booking a student too** (§3.5), or only self-booking?
- **O-4. Is the closure manual or time-bounded?** If time-bounded, is it reopened automatically at
  a given moment (MSK/UTC, §1.2), or only by hand?
- **O-5. What is the error code and the order of checks?** Where does the closed-window check sit
  relative to `NO_SHOW_LIMIT`, `WINDOW_CANCELLED`, `SLOT_TAKEN` and `TOO_LATE`; is the new code
  returned in `Slot.blockReason` for every blocked slot? Proposed name: `WINDOW_CLOSED`.
- **O-6. Is the reason mandatory, how long may it be, and who sees it?** All students in
  `listWindows` (like the reason of a cancelled window, D-10), only the host and the teacher, or
  nobody? Is it shown in the window header, in the refusal banner and in `listMyBookings`?
- **O-7. What happens in the day schedule while the window is closed?** `getDaySchedule` returns
  only windows with `status = 'open'`; must a closed window stay visible to the host and the
  teacher, and can attendance still be marked (see also O-2)?
- **O-8. UI wording.** The `closed` slot variant is already labelled "Booking closed" for the
  2-hour threshold (§3.4). Should the temporarily closed state have a different label, for
  example "Booking closed: {reason}" or "Closed by the teacher", so the two states are not
  confused?
- **O-9. State transitions.** May a closed window be cancelled? May a cancelled window be
  closed? Does reopening restore booking immediately, and does it change the no-show counters
  (it should not - confirm)?
- **O-10. Notifications.** D-17 says there are no reminders or notifications in the MVP; confirm
  that closing a window does not notify anyone and students see the state only in the API/UI.

## Impact (after the owner answers)

- `docs/reglament/REG-QUEUE-2.md` or a new active edition - the owner adds a clause; or
  `docs/product/owner-decisions.md` - a D-NN decision.
- `openspec/changes/temporary-window-closure/specs/windows/spec.md` (and `booking` if O-2/O-3
  touches booking) - scenarios for close, reopen, refusal, roles and the check order, citing the
  new clause or D-NN.
- `api/openapi.yaml` - `Window` shape, close/reopen operations, a new `ErrorCode`, bumped
  `info.version`; regenerate models and client.
- `backend/app/rules.py`, `service.py`, `db.py` - the state, who may change it and the check
  order; scenario tests and the consistency test (`Slot.bookable` equals the `createBooking`
  outcome at the same moment, as for the other reasons).
- `design/state-map.md` §1-§4 and §7, `DESIGN.md`, `design/screens/*.html`, `frontend/src/view.ts`.
- `docs/help/` - tell students what a closed window means; checked by `tools/ai/docs_check.py`.
- Day schedule query if O-7 keeps the closed window visible.

## Not done

- No production code, contract change or spec delta is written for this scenario: the product
  rule belongs to the owner. This proposal is the input for the owner's decision.
