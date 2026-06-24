# F19 — Tax receipts

**Status:** Proposed · **Depends on:** F11 (Gift Aid declaration), F12

No tax/Gift Aid infrastructure exists anywhere. Annual aggregation is a
straightforward query once F11/F12's Gift Aid model exists; PDF generation is
genuinely new (no PDF library in the project today) and should generate once
at confirmation time and store the file, not regenerate on-demand, since tax
documents need to stay stable. Open question worth flagging early: is this
being built to real HMRC Gift Aid compliance, or as a simplified
approximation?

See [F19-tax-receipts.md](F19-tax-receipts.md) for the full doc.
