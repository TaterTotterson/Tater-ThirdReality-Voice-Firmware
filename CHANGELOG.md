# 0.2.32

- Restore opt-in continuous Bluetooth advertisement scanning, off by default,
  with voice-activity pauses and preserved manual discovery/GATT connections.
- Update to Linux Satellite 1.2.4 at its published source revision and verified
  archive checksum. Keep the existing wake models, S420 hardware audio/AEC,
  pairing, provisioning and signed OTA behavior. Physical BLE/voice testing
  remains pending.

# 0.2.31

- **S420 firmware 0.2.30** includes Linux Satellite **1.2.3**, pinned to its exact published source with verified archive and license checksums.
- Ship the new child/teen/adult Hey Tater MWW/OWW/NanoWakeWord/boundary bundle and update the S420 legacy wake-word overlay to the same MWW weights and calibration.
- Add negotiated version 3 wake-audio streaming with STT-first delivery, idle-only optional training audio, bounded transfers, cancellation on reconnect and legacy fallback.
- Expand shared-runtime source/install and wheel checks to cover the wake-audio module, verifier priority and close-miss collection. Preserve the S420 hardware audio/AEC, controls, pairing and signed OTA behavior.
- Fix firmware structure validation to accept the confidence-carrying wake fan-out call.

# 0.2.29

- Update the shared Tater Linux Satellite runtime to 1.2.2, pinned to its exact
  published commit with verified source and license checksums.
- Fix custom wake-model activation when startup and incoming settings trigger
  overlapping downloads. Each writer uses a unique temporary file and publishes
  only a complete model, preserving the previous file if a write fails.
- Cover custom microWakeWord, openWakeWord, NanoWakeWord, and wake-boundary model
  and bundle caches. Verify the fixed helper is included in the S420 runtime wheel.
- Clarify setup and settings through Tater or the Home Assistant bridge, and
  document wake boundaries and recommended dual-detector wake confirmation.
- Existing devices can install the signed OTA while preserving their settings.
  Physical S420 verification of this update remains pending.

# 0.2.28 - 2026-11-21

- Fix the runtime wheel packaging failure caused by declaring its Python
  package version as both static and dynamic. CI now builds the wheel with
  Buildroot's Python packaging tools before starting the full firmware build.
- Build directly from the published shared Tater Linux Satellite runtime.
  Remove the separate shared Python copies and the superseded backport patches.
- Use the Native/Echo wake-boundary model and preserve early command audio
  through wake verification, wake sounds, and voice-start setup.
- Keep S420 capture/AEC, LEDs/buttons, provisioning, signed OTA, existing
  settings, and the init-managed Sendspin player in the hardware adapter.
- Validate the actual pinned and installed runtime, including its source
  checksum, instead of inspecting old patch text. Source updates retain the
  previous pin if the hardware patch or Python compilation fails.
- Unit and source-install checks pass; physical S420 testing remains pending.
