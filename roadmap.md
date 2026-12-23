# Insightly issue report follow-up

- [x] Read the issue report and preserve the rejected featured-Notes rollback.
- [x] Confirm the app's configured external project is `xprysgjlwouonpylgusb`; leave the separate managed project untouched.
- [x] Read-only live checks: `ai-tutor` returns 500; `lipawin-payment` and `lipalink-payment` are not deployed; anonymous profile reads are denied.
- [ ] Repair Iris with Groq streaming and enforce sign-in plus an active trial/Pro entitlement on every AI function.
- [ ] Replace the missing payment function call with one external-backend payment flow; make activation idempotent, retain late confirmations, and repair admin approval.
- [ ] Keep profiles private and verify subscription-row behavior against the external database where access permits.
- [ ] Preserve deletions across device sync and clear account-specific local data on sign-out.
- [ ] Consolidate Android Google OAuth callback handling and implement native task/class reminders.
- [ ] Correct dashboard note counts, plan feature claims, paper navigation, curriculum choices, sponsor copy, and obsolete Gemini references.
- [ ] Finish the personal Notes editor toolbar, 200+ wallpaper library, Notes tools, and Iris Insights actions without restoring the rejected featured-Notes rollout.
- [ ] Add official Insightly Android launcher/adaptive icons and branded splash resources; build and verify only when Android tooling is available.
- [ ] Run focused tests, typecheck/build checks, browser smoke tests, and mobile layout checks; do not publish or release before verification.

## External blockers

The built-in backend tools are bound to a different managed project. Do not deploy or mutate that project. The external project needs its Edge Functions deployed through the existing external deployment path; live payment secrets and authenticated-user/trigger behavior could not be inspected with the available read-only public access.
