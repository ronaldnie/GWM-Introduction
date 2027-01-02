# GWM improvement ideas — lessons learned

Evidence-backed candidates for a future GWM, from the weekly series
trials (Dec 31, 2026). Status distinguishes fixed decisions from
candidates still needing validation. The W13 robustness week
(Mar 17, 2027) is the planned public capstone for the first four rows.

| Lesson | Evidence | Status | Future GWM implementation |
|---|---|---|---|
| Cap matching/wavelet frequency at Nyquist; declare above-Nyquist unresolved | RSN825: a 50.12 Hz wavelet at dt = 0.02 s aliases to 0.119 Hz, PGD 0.045 → 8.93 m in one step; cap converges in 44/38 wavelets vs 2000-wavelet cap | Candidate general rule; W13 | `f_match_max = min(target max, Nyquist)` as default/reporting; user chooses interpolation or a finer-sampled seed if a higher band is required; report capped-band and full-band misfit separately |
| Constant gamma = 0.80 at all frequencies | 24 converged W1–W3 cases: 24/24 retained, total wavelets −13%, correlation median +0.017 | Default candidate; validate on a full 30-seed week and in combination | Expose `gamma` clearly; default candidate 0.80 after validation |
| Low-frequency gamma rescue | gamma_low = 0.5 below 0.5 Hz fixed W3 Random 1 and reduced hard-case divergence; costs wavelets on converged cases | Fallback only | Retry rule if low-frequency trap/unconverged: gamma = 0.5 below 0.5 Hz, then 0.1 if still trapped |
| Selective low-frequency FAS pre-conditioning | FAS adjustment below 0.5 Hz only where Sa/target is outside 0.90–1.30, phase kept, plus Nyquist cap: W3 failures 4/4 converge in 35–80 wavelets; controls use fewer wavelets | Candidate general sequence; watch PGD | Optional pre-step before wavelet matching, phase kept, with caps/damping/revert; report stage metrics and PGD |
| ZPA flip threshold 1.05× **true ZPA** (not Sa at band top) | Audit: defaulting the flip threshold to the last target ordinate used Sa(top)/ZPA = 1.0145 (W1), 1.0010 (W2), 1.0788 (W3/W4 CEUS; Sa(100 Hz) is not ZPA). With threshold = factor × true ZPA (0.3 g), 1.05 gives median PGA/ZPA 0.989, 19/28 within ±5%, 28/28 converged | **Fixed at 1.05× true ZPA** (Dec 31, 2026); flipping criterion only; validate full week/combination | Separate `pga_anchor`, `zpa_true`, `sa_top`, `zpa_flip_factor = 1.05`; never default the flip threshold to the last target ordinate; report PGA/ZPA, Sa(top), and clipping |
| Acceptance / backtracking / best-state retention | Common trap in unconverged cases: full-strength steps can worsen misfit and the best state is lost; but FAS + Nyquist cap solved the W3 failures, and best-state resume tested worse | Not default; reserve | Only if failures remain after the general sequence; one general acceptance rule, no collection of special guards |
| Animation/history recording | W2 Rank 1 / Random 6 GIFs reproduce final histories exactly; W3 wavelet-by-wavelet scrubs diagnosed the failure triggers | Approved capability | Built-in event ledger, milestone snapshots, selected-case wavelet-by-wavelet scrub, GIF/scrub export |
| Interesting-case selection | Shortlist typical / hardest / unconverged / best-restraint / PSD-repair cases with group diversity | Approved workflow | Week-level scoring with reasons; human picks 1–2 to animate |
| History retention | Keep all case histories for some time; ask permission every 2–3 weeks before purging histories not posted or included in any page; never purge released data | Standing rule | Retention manifest with protected flags; purge is dry-run + permission only |
| Sampling-consistency wording | Agreement above a record's Nyquist frequency is not resolved physical content, and it can damage the resolved band | Publication-ready | Declare the matching band in protocol and results; disclose any unresolved band |

## Principles behind the table

- The algorithm must stay generally applicable: compare unconverged
  against converged cases before choosing the next exploration step,
  and avoid accumulating guards and special rules.
- Capping at Nyquist means both the wavelet frequency and the
  matching/checking limit (as in W1, matched to 33 Hz only). Above
  the cap is unresolved, not claimed; interpolating to a finer time
  step or choosing a different seed is a user decision.
- Sa at the top of the matching band is not the ZPA. The true ZPA
  comes from the design-spectrum definition (for SRP 3.7.1
  Appendix B, Sa/PGA → 1 at high frequency, so ZPA is the PGA anchor).
