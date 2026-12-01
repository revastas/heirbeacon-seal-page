# heirbeacon-seal-page

Offline single-file page for sealing HeirBeacon heir packets.

The page encrypts an heir's payload, splits the key into SLIP-39 2-of-3 word shares, and prepares share 2 to be timelocked with drand/tlock (`tle`). It is meant to be saved and run offline in a browser. It sends nothing over the network.

## Fingerprint

SHA-256 of `seal-page.html`:

    8d35511654d4809c1ee56f9aff02d87a0f125f27eeb198dd1143fcf446d25946

Check it on macOS or Linux with:

    shasum -a 256 seal-page.html

## Review wanted

Feedback is welcome, especially on:

1. Randomness: key and share generation using `crypto.getRandomValues`.
2. SLIP-39 correctness: whether shares interoperate with python-shamir-mnemonic in all three 2-of-3 combinations.
3. Secret hygiene: how keys and shares are cleared from memory and the page after sealing and opening.

Please open an issue with findings. Use test data only, never real seeds or shares.

## Status

Pre-release. Tested end to end on testnet and in a small mainnet dry run. Not yet independently reviewed.
