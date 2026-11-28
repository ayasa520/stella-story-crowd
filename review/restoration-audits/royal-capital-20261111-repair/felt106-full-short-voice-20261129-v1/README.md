# P31 Felt106: restore one complete short voice cue

Only10040043:106 voice changes from empty to vo_adv_felt,advg_felt_odoroki. The complete source cue807.73275–808.50375 has positive gain, full signedNCC0.93568 and effective0.93850 against the original reference. An independent fixed NumPy FIR implementation checks all49Felt cues with target effective0.93761 versus next0.33316; it preserves all weak-tail, reverse and shifted controls. Its samples are not claimed FFmpeg-byte-identical. Original Japanese106 panel coverage contains the whole cue, verified in the complete local source interval. Historical806+relativePTS is qualified using fresh format/audio epoch0 and video0.023; exact old extraction argv and original command phase remain unrecovered.

The earlier source acquisition caller failed in optional frame_rms parsing after its40 decoders had exited0; that original failure is not relabelled successful. No new source sound/video was extracted for this restoration. The full cue is retained including its weak last quarter(.248684), whose cause is not asserted.

The normal save passed complete native undo, full sidecar/stage/manifest/ownership/batch checks,281 other guards and22 protected files. Subjective listening, exact original onset/phase, body/face and saved continuous playback remain pending.
