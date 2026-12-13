# Potential Higher FPS affecting timing correction

So here are some tidbits of info.

```
const float uncredited = held > 0.0f ? delta - held : delta;
const float limit = InDeltaTime + InDeltaTime;

ElapsedTotalSecondsCommitted +=
    std::fmax(0.0f, std::fmin(limit, uncredited));
 ```

This calculation is inside `PagodaMonotonicGameplaySyncTime`

The amount the gameplay clock can advance in a single forward update is limited to twice the supplied frame delta. Assuming (I am assuming heavily here) that update runs once per frame, we get a result like this ![alt text](pics/fram-time-corrections.jpeg) Now what is interesting about this is the function updates `LastKnownTimelinPos` even when it has a limited amount of time commited.

`LastKnownTimelinePos = InMusicTimelinePos;`

There is no visible mechanism inside this function to recover any excess time discarded by that clamp during subsequent normal updates.

## Testing a simmed jump

I compiled the reconstructed C++ timing function and supplied it with an otherwise perfectly smooth timeline, introducing a single additional 20 ms forward jump after one second. These were the remaining differences between the gameplay clock and the simulated audio timeline nine seconds later. 

![alt text](pics/gameplay-clock-lag.jpeg)

So in that particular scenario, someone playing at 240 FPS retained almost five times the timing discrepancy of someone playing at 60 FPS. Now whether the game compensates for that difference is something that I have not gotten round to checking yet and my mushy brain is unsure. 

## Floating point precision issue I found

Now this is what I would consider more interesting.

The gameplay clock stores its accumulated time using float, which is to my non techhy friends, a 32-bit floating-point value.


<a id="second-simulation"></a>
I ran a second simulation representing a three minute song, with the audio timeline providing a new position every 20 ms and gameplay updating at the specified frame rate. 

![alt text](pics/clock-discrepancy-after-three-misn.jpeg)

I then repeated the same simulation using double precision accumulation as a control. Every tested frame rate finished with zero measurable accumulated discrepancy in that control.

The correction clamp was never triggered during this particular test, meaning the discrepancy arose from floating-point accumulation in the reconstructed model.The results also show that the relationship isn't perfectly proportional to FPS. The interaction between the frame interval, audio update interval and floating-point rounding matters.

This is all hypothetical bassed of of the limited reconstruction I have so far completed of the games files.

## Where does beatwarp come into all of this :C

I have a potential relationship with these findings, see my super cool paint diagram. 

![alt text](pics/potential-relationship-with-clocktiming-and-beatwarp.jpg)

The first part of that chain is supported by the reconstructed clock and simulations.

I may just be going full crazy but eh it has been pretty fun finding this stuff out.

![alt text](pics/Frame-8-33-ms-breakdown.jpeg)

I also traced one of the callers and confirmed that it only forwards positive returned rates to the montage playback-rate setter.

[GOTO Part 2](CONTINUATION-OF-HIGH-FPS-CORRECTIONISSUES.md)