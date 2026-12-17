# algo-aes-128-siv

Family: CIPHER. Files dated 24 September 2026; each json file has its OpenTimestamps proof beside it (`.ots`).

The ground-truth file holds one output computed by Python for the input `test message for ground truth` (input as above; key is all zero (16, 24 or 32 bytes by algorithm); IV or nonce is all zero (16, 12 or 8 bytes); ecb, cbc, cfb, ofb and ctr pad with PKCS7; GCM, CCM and ChaCha20-Poly1305 use a 12-byte nonce and no associated data; DES uses TripleDES with the 8-byte key repeated three times; output from Python cryptography.)

`vectors/standard` holds no test vectors.

The JavaScript and Rust entries in the ground-truth file name a library; no JavaScript or Rust output was computed.

`vectors/hostile` holds 2 files: `aes-128-siv-hostile-vectors.json` 32 entries; `aes-128-siv_hostile.json` 5 entries. These entries give an input and an expected-behavior label; 0 of 37 entries carry an `expected_output_hex`.

The generator is `generator/generate_ground_truths_v2.py` at the root of this repository.
