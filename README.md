# Cancellation census validation

Recount the recorded static census and separately check aggregate agreement in a small validation sample from *Cancelled, but Done*.

| Population | Outcome | Count / denominator |
| --- | --- | ---: |
| Non-ambiguous JavaScript/TypeScript packages with tool handlers | Did not consult the cancellation signal, including signal-read-only classifications | 14,310 / 14,526 |
| Validation sample classified as cancellation-aware | Consulted the signal in validation | 11 / 20 |
| Validation sample classified as not aware | Did not consult the signal in validation | 20 / 20 |
| Both validation strata | Agreed with static classification | 31 / 40 |

The static denominator excludes 220 ambiguous classifications from the 14,746 packages with handlers. The validation sample is stratified and is not another census or a population estimate. Do not add its denominators to the census denominator.

## Run offline from a clean extraction

Use Linux and CPython 3.12 with only the standard library. The input and reference are included; there is nothing to download. Set `READER_PIN` to the SHA-256 of `TREE.json` from the reviewed revision or a trusted receipt, then run these commands from the extracted reader root, without Git metadata:

```sh
python3.12 -I -B replay.py verify --manifest-sha256 "$READER_PIN"
python3.12 -I -B replay.py replay --manifest-sha256 "$READER_PIN"
PYTHONNOUSERSITE=1 python3.12 -B -m unittest discover -s tests -v
python3.12 -I -B replay.py verify --manifest-sha256 "$READER_PIN"
```

`verify` checks the exact inventory. `replay` prints the four numerator/denominator pairs and the excluded count only after they match the frozen reference. Both exit nonzero on failure and write no files. The CI workflow gets its pin from the revision under test; this is not a separate release attestation. See [data and limitations](DATA.md) and [release status](NOTICE.md).

## License

The reader code uses the MIT license in [LICENSE](LICENSE).
