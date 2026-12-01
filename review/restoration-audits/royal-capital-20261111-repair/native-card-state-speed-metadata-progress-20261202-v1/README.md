# Original Card Animator state speeds, metadata publication

This change inserts Card_wait state_speed1 and Card_in state_speed2 into assets/player/transitions.json. Every old parsed value and raw byte is preserved by insertions only. Clip stops remain1/60 and0.5; original key times/coefficients are unchanged. Metadata SHA256 is82908e75dbd4b6fcfd378ddea034344d97176f2e635794f5b9435eb709688636 (12130B).

Root executed the actual project Assets and card_controller_resources on ARM311 against only the original4844B Card controller, SHA256dcdeb373274faf8821a7eea3a9143a1a697882fe935a705c71ab3dafa890a30a. The actual speeds1/2 and full provenance exactly match this profile. This is original serialized-state evidence, not a claim about all runtime Animator overrides or full body acting.

The currently deployed C656/Workerb296 does not read either new speed field, so this publication does not change its playback. The local private Cde44 source has the duration conversion and diagnostics and has built successfully, but it is not deployed or visually accepted. Future normal QA must read the real unrevisioned main profile response and record its exact SHA; a QA script SHA does not bind that endpoint. No future HTTP response is fabricated here.

Root exporter/config changes preserve these original factors on future export. A separate two-hunk compatibility correction moves the optional font import into font() and obtains the registered UnityPy file rather than the1.10.x loader's None return. Old dirty Root bytes are backed up and preserved outside these exact hunks; this commit archives patches, not whole unrelated Root edits. No package/environment installation or full font bake occurred. Native source, independent reviews and actual single-controller proof are included.

No native/review scene, motion token, first-three protected file, dialogue, face or BGM was changed. QA17/Crusch body candidates and the full chapter goal remain unaccepted. The next step is actual main HTTP verification and normal complete16-to17-to18 playback before any player deployment.
