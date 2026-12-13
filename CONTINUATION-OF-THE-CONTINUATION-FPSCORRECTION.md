# Part 3, Exciting I know?

## I have traced Beatwarp all the way to Unreals anim playback

The reconstructed execution path now looks like this.

![alt text](pics/BeatWarp-Execution-Path.jpg)

This establishes where the calculated animation speed is actually handed to Unreal.

### The abnormal rate warnings are particularly important

```

[BeatWarpPlayer] Set the rate to 0.001260.
That's abnormal - consider changing the beat warp
settings of this target.

```

I've confirmed that the inspected playtest code can pass extremely low positive playback rates directly to Unreal.

The abnormal rate check issues a diagnostic. I found no minimum rate clamp between that calculation and the local animation setter on the path examined.

![alt text](pics/abnormal-beatwarp-rates.jpeg)

That final value is sufficiently low to make an animation appear almost completely stationary if the engine maintains the requested rate.

## Beatwarp doesn't necessarily recalculate the rate ever new frame :/

The normal component tick calls:

```
UpdatePlayRate(false);
```

nside the active section update, the reconstructed decision is effectively from what I gather (I am mushy brained at the moment)

```bool recalculate =
    HasValidPlaybackDistributionCurve ||
    bForcePlayRateReEval;

if (recalculate)
{
    const float rate = GetRateForBeatWarp(active);

    if (rate > 0.0f)
        SetMontagePlayRate(montage, rate);
}
```

There are additional conditions for long notes and completed sections.

This means an animation section without a playback distribution curve can retain its initially requested speed until another condition forces an update.

I tested this with a controlled example in which 9 ms of animation remained and the musical target was 150 ms away.

![alt text](pics/9ms-controlled-example.jpeg)

I also found that the hit-stop completion handler explicitly requests a forced recalculation.

```
void UPagodaBeatWarpingComponent::HandleHitStopEnded(...)
{
    UpdatePlayRate(true);
}
```
## The spooky super mysterious -1

I previously discovered the fixed 8,33ms threshold in the rate calculation. I have now traced its callers.

The outcome depends on whether the anim section has already started.

![alt text](pics/mysetrious-1-behaviour.jpeg)

My guess at the mechanism for a sequence like this:

![alt text](pics/funky-dunky-guess-at-playback-mechs.jpg)

This behaviour could produce a visible hold followed by a sudden movement.

## Going back to my high fps theory

I ran another 6,000 synthetic animation entry tests across six frame rates. (I am okay I promise)

This time I isolated Beatwarps fixed timing threshold from the audi clock interpolation issue.

I used a 50ms anim section, a musical target 12ms away and 1,000 different sampling delays at each frame rate.

![alt text](pics/1000-sample-result.jpeg)

This now is making me look schizo as it is an interesting counterexample to my earlier theory.

To sum it up we now have potentially competing effects.

- Higher FPS can worsen gameplay clock corrections when the audio backend supplies positions in sufficiently large steps.

- Higher FPS can improve BeatWarp entry timing because the game has more opportunities to detect an animation section before the fixed cutoff.

That *could* help explain why different players experience different results when changing their FPS.

## I went back and checked actual logs provided to me

I analysed seven existing November game logs and compared their warning sequences against the reconstructed rate calculation.

![alt text](pics/log-overview-stats.jpeg)

One particularly interesting example comes from the previously documented aerial combo.

![alt text](pics/aerial-combo-results.jpeg)

The calculated rate increased approximately 72.9 times in 49 ms.

Under a simplified calculation with one unchanged target, a constant multiplier and no increase in remaining animation distance, that rise would require at least 598.5 ms of music clock advancement.

That makes ordinary clock drift alone a poor explanation for this particular sequence, assuming the earlier build calculation still applies.

So, where are we at guys? Well, I don't really know I feel myself going more insane by the minute. Anyways, the list of are as possibilities follows:

- A changing playback distribution curve.
- A different musical target being selected.
- An animation position being moved backwards.
- A changing playback multiplier.
- Multiple BeatWarp calculations for different animation sections or actors.
- Implementation changes between game builds.

### Besides that I may have found a poss explanation for duped warnings

The game has a separate calculation for an attack indicator. Both the animation entry and the indicator check can request a BeatWarp rate during the same update.

This means two identical warning lines in one frame could correspond to a single animation playback-rate request.

The original logs don't include enough identifying information to confirm that this accounts for every duplicate.


## A semi new discovery about beatwarp.

I've reconstructed the path that decides which musical beat an attack should synchronise with, and connected it to the previous animation playback model.

I also examined both variants of the sprinting slide kick. Each contains five Beatwarp sections, all configured to search forwards for the first available beat or half-beat.

Running those settings through the reconstructed logic produced this result at 130 BPM.

| | Attempt A | Attempt B |
|---|---:|---:|
| Difference in starting time | 0 ms | +1 ms |
| First musical target | 1.461538 s | 1.692308 s |
| Time until first target | 278.96 ms | 508.73 ms |
| Requested animation speed | **1.167×** | **0.414×** |

Woah lets go md table maker no more ramming jpegs in.

A difference of just one millisecond across a particular timing boundary caused all five musical targets to move approximately 231 ms later.

The first animation section went from playing slightly faster than normal to playing at less than half speed.

That gives us a plausible explanation for why an attack might occasionally feel unusually sluggish despite being performed under apparently identical circumstances.

### Now what does this mean for this schizo posting?

I ran another 28,000 comparisons to investigate how sensitive target selection is to frame-length delays. I am fine seriously.

| Simulated delay | Percentage of starting positions that changed targets |
|---|---:|
| Fixed 1 ms | 0.45% |
| 60 FPS | 7.25% |
| 120 FPS | 3.65% |
| 144 FPS | 3.05% |
| 165 FPS | 2.65% |
| 240 FPS | 1.80% |
| 360 FPS | 1.20% |

Each FPS example introduces exactly one frame of delay before selecting the target.

Now what next? Well here is what I am thinking

| Mechanism | Potential consequence |
|---|---|
| Gameplay clock advancement | Higher FPS can make large, irregular audio updates more susceptible to the clock's advancement limit. |
| Musical target selection | A small timing difference can move an entire attack sequence onto later beats. |
| Animation playback calculation | Very low positive animation speeds can reach the animation system, while approaching the 8.33 ms cutoff can change how a section finishes. |