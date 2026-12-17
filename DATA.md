# Recorded census and validation inputs

`checks.json` contains four category counts and the total from the static census, plus two matched/total pairs from the recorded validation summary. The reader checks that static classes partition the 14,746 packages with handlers. Its numerator is the sum of not-aware and signal-read-only; its denominator also includes cancellation-aware packages but excludes ambiguous classifications. The two validation groups are checked separately before summing their matching counts and denominators.

`reference.json` comes from separate frozen claims records. It retains the exact integer pairs instead of rounded percentages and treats the ambiguous count as an absolute count. Those records describe the same observations as the input, not independent samples. The producer takes only `checks.json` bytes, and the verifier compares its result to the frozen reference afterwards.

No package names, version identifiers, classification cues, operational techniques, package contents, or validation programs are included. No classifier, package, tool server, cancellation control, model or endpoint is run. The reader does not reproduce the original census collection, live validation, other study exhibits, or human labels.
