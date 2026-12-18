# With the Band

I wanted to practice guitar with a band that would play the same four bars as many times as I needed, at whatever tempo I chose.

I built With the Band, a Max for Live device for Ableton Live. When a chord change trips me up, I loop the passage, slow the band down without changing pitch and bring everyone back up to speed as I get comfortable.

![Chord guide render showing G as the current chord, C next, and a smooth countdown](media/teleprompter.png)

*Device panel render. The gold highlight marks the current chord.*

## Keeping chord cues in sync

I wrote a JavaScript cue engine that reads named MIDI clips in Ableton Live’s Arrangement View. Each clip marks the start and end of a chord or lyric line. The engine follows Live’s playhead, highlights the current chord in gold, and counts down to the next change.

I can set Live’s tempo from the same panel or adjust it one beat per minute at a time. The cues follow the arrangement as the tempo changes, so I can watch for the next chord and keep my hands on the guitar.

## The change across the loop

Say I’m practicing a passage that opens on G and ends on D. While D is playing in the last bar of the loop, the guide needs to preview G at the start. The cue engine looks across the loop boundary so the upcoming chord reflects what I’ll hear when the playhead wraps.

[View the portfolio project](https://ryan-moszynski.vercel.app/#work/with-the-band)

*Technical overview. Source code is private.*
