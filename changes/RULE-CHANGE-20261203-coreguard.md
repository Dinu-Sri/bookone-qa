# RULE-CHANGE-20261203-coreguard

- Author/date: Claude Code (Opus 5.5) for the owner, 2026-12-03. Rulebook base: Git `a319fb28abc003f618e64966a5f626f6f51cec72`, version 1.0.0, hash `abcdd8970b1c36e62a97c6a111d6088ca97067ad3d6e954f64250b67989b39fc`.
- Rules, all new at revision 1: RB-PAY-03 (BR-1), RB-PAY-04 (BR-2), RB-PAY-05 (BR-3), RB-INV-05 (BR-4), RB-PUR-02 (BR-5), RB-ACC-02 (BR-6). Effective 2026-12-03, rulebook 1.1.0 (additive).
- Classification: product decision. The owner was shown all six rules and replied "agree to all" on 2026-12-03.
- Old required behaviour: not stated as separate rules. BR-ACC-04, BR-ACC-06, BR-SAL-02, BR-PUR-01 and RB-PAY-02 are unchanged and still apply.
- New required behaviour: see the rules. Source: product `docs/coreguard/IMPLEMENTATION_GUIDE.md` section 6.11 at the SHA in source P-COREGUARD.
- Applies to: see each rule. RB-PAY-05 applies to VAT-registered companies.
- Worked examples: normal and refused cases are in each rule. Concurrency is covered by BR-ACC-04.
- Conflict/compatibility: posted facts stay as they are. No existing rule, case or result changed.
- Late records: BR-4, BR-5 (product Step 7) and BR-6 (product Step 2) should have been added before their product steps. They were not, because this repository was outside the coding session's authorization until today.
- Tests/workflow IDs: none bound. New QA cases, including the customer statement journey for third-party payments, are still to be written.
- Expert review: pending. CA-Q1 (VAT on advances) and CA-Q10 (third-party payments and attachment defaults) are open.
- Product change records: `CHG-20261202-coreguard-step-7.md`; the Step 8 record follows.
- Validation: rulebook, workflow, library and UX metadata checks pass. No product behaviour was run by QA for this change.
- New rulebook hash: `fc380c2ee8829dc7ad3fee6de49cdd9d7d325470bc4e37f97eae4e4bacffb0c7`.
- Impact review: additive rules only. Workflow catalog, library and the eight casebooks now name rulebook 1.1.0; no book, journey, case or expected result changed, so their own revisions stay. Historical records in `memory/` and `reviews/` keep their old version and hash.
- All 34 steps of `pnpm check` were run one by one on the base and on this change, with identical results. `backup:plan:check` fails on both.
