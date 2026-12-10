- tollbooth-dpyc 0.138.0 → 0.139.0. Schema preparation is version 7 and no
  longer creates the `anchors` table; existing tables are not dropped.
  OpenTimestamps ledger notarization is removed: the tools `notarize_ledger`,
  `get_notarization_proof` and `list_notarizations`, the modules `tollbooth.ots`
  and `tollbooth.tools.notarization`, the Neon vault methods that read and wrote
  anchor rows (including `fetch_all_balances`), the `OperatorRuntime` and
  `TollboothConfig` arguments `ots_enabled` and `ots_calendars` (passing them
  raises TypeError), and the empty `ots` extra. This Authority no longer passes
  `ots_enabled=True` to the runtime, so the server starts. A stored pricing
  model that still names the retired tool ids still loads. The `anchors` table
  is left in place.
