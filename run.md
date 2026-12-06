# Linked narration: a real run on #8938 to #8941 (branch narration/4-set at b777c63b5)

### Make a voiced sample project (real Kokoro voices, real whisper captions, media-use's files)

```console
$ node $DEMO/make-project-v2.mjs $P
Made $P: l1 1.664s at 0.5s, heard "Welcome to the Renewal Desk."; l2 1.835s at 3.164s, heard "Fourteen renewals are due today."; l3 1.536s at 5.999s, heard "Start with the one at the top."
(exit 0)
```

### Render it as it is

```console
$ hyperframes render $P -o $OUT/before.mp4 > /dev/null 2>&1 && echo rendered before.mp4: $(rendered $OUT/before.mp4)
rendered before.mp4: 9.000000 audio video
(exit 0)
```

### Adopt it: write narration.json and link each clip

```console
$ hyperframes narration init --dir $P
Wrote narration.json with 3 lines from media-use; linked 3 clips, captions in index.html.
(exit 0)
```

### Each line and its state

```console
$ hyperframes narration list --dir $P
l1      1.664s  in sync                          Welcome to the renewal desk.
l2      1.835s  in sync                          Fourteen renewals are due today.
l3      1.536s  in sync                          Start with the one at the top.
(exit 0)
```

### Everything in sync

```console
$ hyperframes narration check --dir $P
Narration is in sync: every line's voice, clip and captions match narration.json.
(exit 0)
```

### Edit line l2 in the script, with an emphasis mark in CAPITALS

```console
$ node -e "const f='$P/narration.json';const m=JSON.parse(require('fs').readFileSync(f));m.lines[1].text='Twenty renewals are due TODAY.';require('fs').writeFileSync(f,JSON.stringify(m,null,2)+'\n')" && echo edited
edited
(exit 0)
```

### Lint sees the drift

```console
$ hyperframes narration check --dir $P
warning narration_audio_stale: Narration line l2 needs re-voicing: its text changed.
info narration_transcript_mismatch: Narration line l2 says "Twenty renewals are due TODAY.", but its captions read "Fourteen renewals are due today.".
(exit 1)
```

### What re-voicing l2 would change

```console
$ hyperframes narration set l2 --dir $P --dry-run
Would write line l2: 1.707s, 5 words, assets/voice/l2-caa66b29.wav. 5 caption words became 5 in index.html.
Files: index.html, audio_meta.json, narration.json
(exit 0)
```

### Re-voice l2 (Kokoro, then whisper transcribes that clip alone)

```console
$ hyperframes narration set l2 --dir $P --who demo
Wrote line l2: 1.707s, 5 words, assets/voice/l2-caa66b29.wav. 5 caption words became 5 in index.html.
Files: index.html, audio_meta.json, narration.json
(exit 0)
```

### In sync again: the CAPITALS are kept in narration.json and don't count as a mismatch

```console
$ hyperframes narration check --dir $P; grep -n 'TODAY' $P/narration.json
Narration is in sync: every line's voice, clip and captions match narration.json.
27:      "text": "Twenty renewals are due TODAY.",
(exit 0)
```

### l2's clip and caption words now (as whisper heard them)

```console
$ grep -n 'vo-l2' $P/index.html; l2words
18:    <audio id="vo-l2" src="assets/voice/l2-caa66b29.wav" data-start="3.164" data-duration="1.707" data-track-index="1" data-narration-line="l2"></audio>
Twenty 3.164 | renewals 3.564 | are 4.044 | due 4.204 | today. 4.444
(exit 0)
```

### Render it again

```console
$ hyperframes render $P -o $OUT/after.mp4 > /dev/null 2>&1 && echo rendered after.mp4: $(rendered $OUT/after.mp4)
rendered after.mp4: 9.000000 audio video
(exit 0)
```

### One history entry for the whole re-voice

```console
$ hyperframes history --dir $P
bb90d729  11s ago  demo  narration: re-voice l2  (assets/voice/l2-caa66b29.wav, audio_meta.json +2)
a7a4bafc  11s ago  Outside  Changed outside the app  (narration.json)
8010fc9e  25s ago  You  narration: init  (index.html, narration.json)
(exit 0)
```

### A take that would run into the next line is refused

```console
$ hyperframes narration set l2 'Twenty renewals are due today, so start with the one at the very top of the list.' --dir $P
The new take (4.48s) runs into line l3, which starts at 5.999s on the same track. Shorten the line, move line l3, or pass --no-retime to accept the overlap
(exit 2)
```

### Undo puts every file back

```console
$ hyperframes history undo --who demo --dir $P | head -1
Undid bb90d729: 15509f80  0s ago  demo  Undid: narration: re-voice l2  (assets/voice/l2-caa66b29.wav, audio_meta.json +2)
(exit 0)
```

### ...so l2 is out of date again

```console
$ hyperframes narration check --dir $P
warning narration_audio_stale: Narration line l2 needs re-voicing: its text changed.
info narration_transcript_mismatch: Narration line l2 says "Twenty renewals are due TODAY.", but its captions read "Fourteen renewals are due today.".
(exit 1)
```
