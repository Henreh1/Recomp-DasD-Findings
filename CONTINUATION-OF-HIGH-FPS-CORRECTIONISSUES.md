# Continuation of my ramblings from [this file. I am sane I promise.](HIGHFPS-CORRECTION-POTENTIAL-ISSUES.md)

## The game has three separate timing stages

This is a reconstructed path of an older build. So it may not be 100 percent accurate but it is honestly the best I can do without driving myself off of a cliff.

![alt text](pics/Music-Path.jpg)

The interpolation worker has several interesting values in the playtest executable.

![alt text](pics/Interpolation-stuff.jpeg)

The last two are particularly relevant to my belief that FPS can be tied to the desynch issues people are yapping about.

## Higher FPS reduces how much timing error the game can correct per frame

The gameplay clock limits how far it can advance when the audio timeline moves forward.

![alt text](pics/gameplay-clock-limitation.jpeg)

Imagine the audio backend reports a new position every 20 ms. The interpolation worker can predict up to 10 ms ahead. Under certain frame alignments, the remaining jump can exceed what a 240 FPS gameplay update is permitted to accept.

The excess movement can be discarded.

At 60 fps the same jump fits comfortably within the correction limit.

## The shameful 282 simulated playback tests

I've tested the reconstructed C++ with interpolation, beat timestamp correction and the actual reconstructed next beat calculation linked together.

Each simulation represents three minutes of playback. I varied FPS, audio update frequency, worker polling frequency, tempo and the alignment of audio updates with frames.

These are the results at 130 BPM, using a simulated 1 ms worker interval.

![alt text](pics/282-sim-shamefulIK.jpeg)

These values represent the 95th percentile of absolute beat prediction error across different audio update alignments.

The important finding is that the frequency at which the audio backend supplies fresh positions makes a substantial difference.

With frequent updates, the difference between 60 and 240 FPS is tiny. With less frequent updates, the difference becomes much more significant.

### The earlier 23ms result

Check out the [second simulation](HIGHFPS-CORRECTION-POTENTIAL-ISSUES.md#second-simulation) results. 

Now regarding this, I reproduced it exactly, within rounding.

However, I've also discovered that the game refreshes its beat timestamps using the gameplay clock and compensates for elapsed time since the beat boundary.

That means accumulated gameplay clock drift can partially cancel out when calculating the next beat.

The earlier 23 ms figure therefore overstated what we could infer about visible desync. The more useful measurement is the actual error in the predicted beat timing, which the new tests now calculate.

## The beatwarp hardcode limit of 8.33ms

This is probably the most interesting discovery for the previous animation investigation.

Inside `UPagodaBeatWarpPlayer::GetPlayRateForSyncTarget`, I found a fixed value equivalent to:

```
1.0f / 120.0f
```

The reconstructed decision, simplified to its essential behaviour, looks like this.

```
if (RemainingMusicTime > 1.0f / 120.0f)
{
    return MusicPlaybackRate
        * RemainingAnimationTime
        / RemainingMusicTime;
}

return IsLongNote ? 1.0f : -1.0f;
```

There are additional branches for latency compensation, long notes and playback distribution curves.

The threshold remains fixed regardless of FPS.

[GOTO Part 3](CONTINUATION-OF-THE-CONTINUATION-FPSCORRECTION.md)