# Three.js miner for prompt photos

This miner drafts Three.js code for each prompt photo through the competition witness and improves it over several rounds.
A round is kept only when its renders move closer to the photo, and one module is handed back per prompt.

## Origin

This code is based on [Olauge-Secret/gadwall-tarn-wick](https://github.com/Olauge-Secret/gadwall-tarn-wick) (commit 88d49dd), with two changes for photos at least 1200 px wide: the round 7 and round 9 edits use gpt-6.3-astra, and from round 8 a whole rewrite of a large module is sent as a single SEARCH/REPLACE edit.

## Third-party code

`miner404/patch.py` and the SEARCH/REPLACE edit format come from kaito0311/3d-gen-sub (MIT License, see `NOTICE.md`).
