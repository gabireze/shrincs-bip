# SHRINCS test vectors

Run `python3 gen_test_vectors.py` from the repository root to regenerate the
CSV files. The `.fp` files contain the SHA-256 hashes of the generated files.

`signatures_verify.csv` can be used without any signing code. Decode `message`,
`ctx`, `pubkey`, and `signature` from hex, with an empty field denoting empty
bytes. Verification should succeed for rows with `expected_valid` set to `1`
and fail for rows set to `0`.

The stateful positive cases use UXMSS leaves at depths 8 and 9, where the
serialized leaf index increases from one byte to two. The stateless positive
case uses the same key and context. Each negative case changes one field of a
positive case.
