# Roadmap

Current version: **v0.3.1** ("Observability & CD")

## Completed

### Phase 1: Configuration Logic

- [x] Add `config` and `dirs` dependencies
- [x] Define `Config` struct (using `serde`)
- [x] Implement config loading from `XDG_CONFIG_HOME` or `--config` flag

### Phase 2: Lazy Architecture

- [x] Create `ClientManager` struct
- [x] Move `spawn` and `initialize` logic from `main.rs` into
      `ClientManager::get_or_spawn`
- [x] Update `LspBridgeHandler` to use `ClientManager`

### Phase 3: Cleanup & Optimization

- [x] Update `document_cleanup_task` to communicate with `ClientManager`
- [x] Implement server shutdown logic when no documents are open for that
      language

### Phase 4: Context Awareness ("Smart Wait")

- [x] **Progress Tracking:** Monitor LSP `$/progress` notifications to detect
      "Indexing" states
- [x] **Smart Blocking:** Block/Queue requests while the server is initializing
      or indexing
- [x] **Internal Retry:** Retry internally if a server returns `null` shortly
      after spawn
- [x] **Status Tool:** Add `catenary_status` tool to report server states

### Phase 4.5: Observability & CD

- [x] **Session Monitoring:** Add `catenary list` and `catenary monitor`
      commands
- [x] **Event Broadcasting:** Broadcast tool calls, results, and raw MCP
      messages
- [x] **CI/CD:** Add GitHub Actions for automated testing, release builds, and
      crates.io publishing

---

## In Progress

### Phase 5: High-Level Tools ("Catenary Intelligence")

Composite tools that provide high-value context beyond raw LSP calls.

- [x] **Auto-Fix:** Add `catenary_apply_quickfix` tool (chains `codeAction` +
      `workspaceEdit` application)

- [x] **Codebase Map:** Add `catenary_codebase_map` to generate a high-level
      semantic tree of the project (synthesized from file walk +
      `documentSymbol`)

### Phase 6: Cleanup & Refinement

- [ ] Pass `initializationOptions` from config to LSP server
- [ ] Support `DocumentChange` operations (create/rename/delete) in
      `apply_workspace_edit`
- [ ] Update documentation
- [ ] **Batch Operations:** Allow querying hover/definition/references for
      multiple positions in a single call to reduce round-trips
- [ ] **References with Context:** Add option to `lsp_references` that includes
      surrounding lines (e.g., `-C 3`) for each result
- [ ] **Multi-file Diagnostics:** Check diagnostics across multiple files in one
      call (useful after multi-file edits)

---

## Future (v1.0.0+)

- [ ] **Semantic Search:** Integrate local embeddings (RAG) for "fuzzy" code
      search (e.g., "Find auth logic")
