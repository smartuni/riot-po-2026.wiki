# Risks and Technical Debts

This document tracks identified technical debt, categorized by priority and domain.

## High Priority (Critical Functionality & Security)

### 1. SenseMate Downlink Support
* **Backend:** Extend `DownlinkService.sendDownlinkToDevice()` to include `deviceRegistry.getAllMateDevices()`.
* **Firmware:** Verify `mate_lorawan.c` handles `GATE_COMMAND` correctly via `tables_merge_record()`.
* **Frontend:** Add UI support (e.g., "Send Job" button) for Mate-specific commands.

### 2. Firmware Table Merge Fixes
* **Persistence:** Fix `tables.c:129` (`self_sequence`) to load from non-volatile storage instead of resetting to 0 on boot.
* **LoRaWAN Sig:** Fix `mate_lorawan.c:343` by providing a proper `signature_buf` to `cbor_deserialize_record()`.
* **Safety:** Add NULL checks to `records.c:100-101` in `get_record_key()`.

### 3. Frontend Downlink Execution
* **Rate-Limiting:** Fix `StatusTables.jsx:183`; handle the boolean return of `tryIncrementDownlinkCounter()` instead of relying on HTTP status.
* **UX:** Add loading states to buttons to prevent duplicate async calls.
* **Registry:** Implement warning/feedback when `DeviceRegistry` is empty.
* **Cleanup:** Remove dead `model/DownPayload.java`.

### 5. SenseMate Signature Verification
* **LoRaWAN:** Ensure the LoRaWAN path extracts signatures for `verify_record()`.
* **Provisioning:** Validate `credential_manager` key loading and ensure `identity-manager.py` distributes the server public key.
* **Testing:** Implement unit/integration tests for signed LoRaWAN downlinks.

### 7. Secret Management (V17 Workaround)
* **Security:** Remove hardcoded private key from SQL migration.
* **Feature:** Implement `POST /api/server-key/generate` (Controller role only).
* **Resilience:** Update `DownlinkService` to use lazy initialization for server keys.

### 8. Node Registration Logic
* **Integration:** Update `NodeManagementService.addNode()` to write to `device_public_keys`.
* **Startup:** Initialize `DeviceRegistry` from the DB on boot.
* **UI/DTO:** Update `NodeRequest` (add `deviceType`) and reflect nodes in the `DevicesPage` dashboard.

---

## Medium Priority (Optimization & Maintenance)

### 4. Docker Caching
* **Backend:** Add `RUN ./mvnw dependency:go-offline` to `Dockerfile`.
* **Cleanup:** Create `.dockerignore` (target/, .idea/, *.iml, .git, etc.).
* **Dev:** Add bind-mounts for live code reloading in `docker-compose.dev.yml`.

### 6. DB Schema Consolidation
* **Cleanup:** Run `DROP TYPE` for unused enums (`status_enum`, etc.) in V18.
* **Standardization:** Unify key storage (BYTEA vs TEXT) and KID formatting (hex vs name vs 'server').
* **Refactoring:** Consider moving `gate_for_downlink` to a `VIEW`.
* **Fresh Deploy:** Create a unified `V1__Initial_schema.sql`.