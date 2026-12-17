# Changelog

All notable changes to `@estelle-ge/dsh-plugin-session-cleaner`.
Versions follow the DSH plugin convention: the package stays in `0.x` while the
host is in the `0.x` series; this release targets `>=0.3.0-rc.3 <0.4.0-0`.

## 0.3.0 — 2026-12-17

### Fixed

- **DSH 0.3 compatibility: permanent deletion works again.** DSH 0.3 removed the
  `connection.requestRejection()` service and moved browser-cookie / Host /
  Origin / peer admission into `WebServer`. The route registered by the plugin
  now declares `auth: 'required'`, which also makes DSH pass the admitted
  `peer` to the handler. Previously every request failed when the host tried
  to reach the removed `connection` service, so deleting a session could not
  succeed. The handler trusts the admitted peer and keeps the legacy
  connection fence only as a fallback for a server that supplies no peer.
- The E2E fixture seeder now selects sessions with a persisted `user/message`
  instead of any log directory. Blank sessions (setup records only) are hidden
  by DSH 0.3 even when archived rows are shown, so they cannot represent a
  visible archived row. This fixes the test harness, not product visibility.

### Compatibility and tests

- `engines.dsh` is now `>=0.3.0-rc.3 <0.4.0-0`; the prior range excluded DSH
  0.3, so the plugin could be rejected or flagged during installation.
- Host unit tests cover server-side admission without a `connection` service,
  the legacy fence fallback, and accepted-peer deletion (48 tests).
- Re-verified against the packaged DSH Desktop 0.3.0-rc.3 distribution's Web
  server: smoke 8/8, host unit 48/48, isolated Web E2E 11/11. The archive switch
  and permanent deletion both work through the current DSH Web server and
  sidebar contracts.
- `README.md` and `DESIGN.md` updated for the DSH 0.3 transport and
  compatibility range.

## 0.2.1 — 2026-12-02

### Fixed

- **The archived-session switch no longer squeezes the 「自动化任务」 row.** DSH
  0.2.2 wraps every panel row in `div.panelEntry` (`display:flex`); the plugin
  used to insert its container next to the row *button*, which made it the
  second flex item inside that wrapper, so `.panelEntryWide > *:first-child`
  collapsed the real button to its icon and the title was ellipsized into a
  stray vertical bar. The container is now anchored on the nav's direct child
  (the entry wrapper on 0.2.2+, the button itself on 0.2.1) via the new
  `rowHost()` helper, so the switch is always a row of the panel list again.
- When 「自动化任务」 is unpinned into the 「更多」 menu, the anchor falls back to
  the last rendered row instead of the second row, so the switch can no longer
  jump under 「插件」.
- `panelRows()` now ignores the plugin's own injected row when collecting
  anchors, which removes a self-anchoring edge case on re-insert.

### Docs

- `docs/dom-recon.md`, `DESIGN.md`, `README.md`: record the DSH 0.2.2
  `div.panelEntry` wrapper, the resulting squeeze rules, and the
  "anchor on the nav child, never on the row button" invariant.
- Compatibility re-verified against DSH desktop 0.2.2-rc.5 (0.2.1-rc.3 still
  supported by the same code path).

### Meta

- `package.json`: added `publishConfig.access: "public"` so the scoped package
  publishes without an explicit `--access` flag.

## 0.2.0 — 2026-11-30

### Added

- Initial published release: destructive `删除会话` action in the session row
  menu (with confirmation overlay and toast), and one global
  `隐藏归档会话` switch in the sidebar panel list, persisted through the
  workspace view store (`archivedFilter`) with a menu-click fallback.
