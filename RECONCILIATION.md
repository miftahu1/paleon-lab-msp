# Site 5 certificate reconciliation

Reviewed on 29 November 2026 against baseline `891c8a7`.

- Client B passed S5-01 on October 21 with 10 days remaining and a Medium
  finding. The same leaf is still served and expired on November 1 at
  16:12:07 UTC. The 10-day expectation describes the intended fixture.
  Restore the near-expiry fixture before repeating S5-01.
- Client C serves a leaf issued by the Paleon Client C Test Root. The leaf
  expired on September 4 at 21:27:34 UTC. The expiry finding remains High.
- Both Let's Encrypt certificate test hosts returned HTTPS 200 with
  successful certificate verification. Their serials and expiry dates
  matched the answer-key comments.
