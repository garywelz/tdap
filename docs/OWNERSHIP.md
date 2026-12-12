# Who owns TDAP

*Recorded 2026-12-12, at Gary's direction.*

## Now: Gary Welz is TDAP's interim owner

TDAP is a hosted engine (`governance/ENGINE_ONBOARDING.md` §2 in
[copernicus-governance](https://github.com/garywelz/copernicus-governance/blob/main/governance/ENGINE_ONBOARDING.md)).
Gary was already its PI and holds the merge gate on this repository. Until a domain researcher
takes the role on, he also holds what the engine's research owner would hold:

- **The research questions.** The three questions in `docs/research_focus.json` stay
  provisional. Suite agents still draft changes to them and Gary decides; nothing is promoted
  automatically.
- **The seeds and the hold list.** The four proposed tdap-q3 seeds and the 65-paper hold list
  wait on Gary's review instead of a collaborator's.
- **Final say in the Engine Onboarding form,** if he chooses to take it. Final say comes only
  from accepting a final-say invitation, so he would invite himself from the admin page. The
  form refuses to delegate final say to the administrator's account, so the invitation should
  go to an address other than that account's.

**Marked limit.** The form has two gates: the final-say owner marks a section final, and Gary
approves it. While Gary holds both roles, the two gates are one person. That is acceptable for
an interim, and it ends when the role is handed on.

## Later: handing the role on

1. Agree the hand-off with the new owner, including consent for how they are named in public
   files (Phase 1 of the onboarding checklist).
2. In the onboarding form, revoke Gary's own invitation. That removes him as an owner and
   clears final say. Then send the new owner a final-say invitation. Between the two steps
   nobody can mark a section final.
3. The new owner must not already be an owner of TDAP when they accept, because the form
   refuses an invitation to a current member. If they joined earlier as an ordinary owner,
   revoke and re-invite them.
4. Update this file, `README.md` and `AGENTS.md` by pull request, and add a BULLETIN entry in
   copernicus-governance.

A route for the final-say holder to hand final say directly to another owner, with no gap, is
planned in Core but not built (BULLETIN entry 051, "Later").
