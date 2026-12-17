# kat-cipher

Ground-truth folders for 212 cipher algorithms, files dated 24 September 2026 (every file in the folders carries that date; each json file has its OpenTimestamps proof beside it). The folders do not record which script wrote them. `generator/` holds both scripts that were saved beside them: `generate_ground_truths.py` (modified 11:33:26 -0700) and `generate_ground_truths_v2.py` (modified 11:40:26 -0700). The ground-truth files were modified from 11:40:30 to 11:41:15, so v2 is the later script and the one saved immediately before them; the timestamps support that and nothing further. One machine path in each script is replaced with `<host path>`; the folders and their OpenTimestamps proofs are byte-identical to the originals.

## What is in the folders

32 folders have a Python-computed output in `ground-truths/ground_truth.json`; 180 hold `NOT_IMPLEMENTED`. 23 of the 32 computed outputs reproduce under the OpenSSL 3.0.13 command line from the constants listed here; 0 differ; 9 were not rechecked (aes-128-ccm, aes-128-gcm, aes-128-siv, aes-192-ccm, aes-192-gcm, aes-256-ccm, aes-256-gcm, aes-256-siv, chacha20-poly1305). The per-folder result is `records/2026-12-17_kat-recheck.tsv`; rerun it with `python3 -I records/2026-12-17_kat-recheck.py <this repository> <out.tsv>`. How the computed outputs were produced: input as above; key is all zero (16, 24 or 32 bytes by algorithm); IV or nonce is all zero (16, 12 or 8 bytes); ecb, cbc, cfb, ofb and ctr pad with PKCS7; GCM, CCM and ChaCha20-Poly1305 use a 12-byte nonce and no associated data; DES uses TripleDES with the 8-byte key repeated three times; output from Python cryptography.

The JavaScript and Rust entries in the ground-truth files name a library; no JavaScript or Rust output was computed.

`vectors/standard/test_vectors.json` exists in 0 folders and holds 0 vectors in total; 0 of them have every hex field made of one repeated byte value (for example key `1414...14`, expected output `5a5a...5a`).

`INDEX.tsv` lists every folder with its counts; each folder has `STATUS.json` and `README.md`.

## Verify

`MANIFEST.tsv` lists SHA-256, SHA3-384 and BLAKE3 for every file, and `signatures/` holds the signatures and the commands in `signatures/README.md`.

ProofBundle
