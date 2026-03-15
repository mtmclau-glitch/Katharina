# Tune Changelog

## Future Work
- Copy values from camshaft timing (the Audi TT 225 map) KFNWSE
- Copy values for ignition timing Need to find this table again KFZW
- Do Linearization work one last time

## Unreleased

## 2026-03-14 - Dyno and Drag Testing

### Reason
- To finalize tuning for race car time!
- NOTE! This happened very quickly, so the changelog will not be complete. This was my best effort.

### Change
- There were numerous changes, too many to list, but I'll try
- KFZW and KFZW2 to adjust ignition map and ignition map when cam timing is active - set to prevent knock
- KLFDRAPP - Locked this table to force wastegate duty cycle to follow prescribed limits
- CWMDAPP = 8 - Set this value to this variable to force the ECU to follow prescribed WGDC limits established in KFLDRAPP
-- I know, I know... this was necessary due to time constratints and will likely produce a bit of a lazy boost response, but hey, it works well enough! :-)
- LAMFA - Adjusted on dyno to reduce AFR through the 3,400 to 4,200 RPM band to reduce AFR spikes that we were encountering (LAMBDA = .7891 in this band)
- LDRXN bumped up a bit in the lower end to prevent sluggish response - throttle plate was closing to keep actual load following requested load at low RPM which is sad
- KFNWSE - Guess what? Adjusting this table like the Audi TT makes more power! We tested it on the dyno, and it works.
-- We set this whole block to 18 (effectively eliminating the timing change) and we saw a general drop in power indicating that we are better off using this
-- We considered setting the whole block to -4 (effectively turning it on all the time) but we reconsidered after worrying that pistons might start contacting valves at high RPM
- KFMIRL - Adjusted this to match exactly what I had finalized in the January tune, which appeared to be the right move
-- Doing this effectively kept the throttle plate open when I demanded it
- KFMIRL - Axis adjusted to include a 6,720 RPM band instead of the stock band which was considerably lower (perhaps I should consider moving this to 7,000)
- grayjay found the PID log value memory locations for the ME7.5! (Way to go grayjay!) I edited the ECU file, then generated a config file for the ME7 Logger and ran the car at the drag strip on 3/14/2026 logging those values. (Thanks for all your work on this!)

### Result
- With CWMDAPP = 8, this locks the WGDC. I may change this behavior later on, especially now that we can log the PID values, but it's working really well for now.
-- This is open-loop boost, I believe? Anyway, the car seems happy and we landed on 255 horsepower at the wheels, and since I fixed the high RPM throttle closure problems today, that number could be a little higher.
- KFNWSE - Setting this to match the Audi TT bumped power and torque. It was a good move. I don't have the dyno charts available to show it, but we decided it was best.
- Bumping KFMIRL up and adjusting the axis value seemed to do the trick for getting the throttle to stay open for us.
- The final binary to use here is 8E0909518AK_Race_Mode_Drag_Strip_3.bin. I am likely going to publish this binary back to trunk and eliminate all the others from trunk. Gandalf branch is where this development was done, and so that is where all the binaries we created will live for the sake of documentation.

## 2026-02-12 - Linearization work Copied

### Reason
- To control boost
- Also, I lowered LDRXN to more realistic values to further control things

### Change
- First, I lowered LDRXN to some values that were slightly above what the car can achieve at lower RPMs - values were derived from logs
-- They are quite low, but it's OK to try this for now
- I then copied over KFLDIMX from the January tune along with the axis values
- I also copied over KFLDRL along with any necessary axis changes
- Note that there are three binaries now--one has the exact same KFLDRL table as before, one has one where low RPM values are all 95, and one where I didn't make KFL changes and only made LDRXN changes

### Result
- It seemed fine
- I ran it with the plussed up setup so far (have not tried the others)
- Power still surged a little as it climbed but very minimal
- It looks like KFLDRL didn't actually copy right - fixed it
- Oscillations happen now in the wastegate where they were well controlled before
- It didn't feel terrible, but it wasn't doing what it was supposed to
- Need to get the oscillations under control on the dyno

## 2026-02-10 - Load Lowered

### Reason
- Overboost may have been related to spike at top end of LDRXN

### Change
- Lower the top of LDRXN to keep the engine from requesting excess boost
-- If you take a look at the boost graph, it's pretty much flat and consistent until the very end where the ECU suddenly requests a ton of boost and it provideth
- I also raised LDRXN everywhere below by changing the LDRXN PSI table to 20 for a long string (up to, and including, the very end of the table)
- I also raised KFLDHBN to match LDRXN in most places, then interpolated Y across to the last four columns
-- I believe that KFLDHBN just needs to exceed LDRXN (at least a little bit) so that it doesn't become the dominant limiter

### Result
- Bad. Sad. Not glad.
- Oscillations got worse
- Will revert to a previous commit.

## 2026-02-10 - KFLDRL normalized

### Reason
- It's time to see how the car behaves with some N75 behavior

### Change
- I reverted KFLDRL from 0 to stock

### Result
- The car ran pretty well
- I observed a few oscillations in WGDC and boost
- Power delivery flattened out momentarily between ~4,500 and 5,000 RPM
- Boost stayed well-under-controll and never spiked but it was a bit low
- A second run where I logged ignition timing showed OK timing, but the car had more trouble controling the turbo
- The engine threw a CEL for overboost after maxing out the pressure sensor a few times--stay below 22 psi

## 2026-02-09 - MLHFM Scaled down 2% (twice)

### Reason
- MAF scaling wasn't matching the model and was significantly higher than the model

### Change
- Decreased MAF table at the 140 g/s region and up by scaling the highest point by multiplying it by 0.98 and then interpolating starting at 140 g/s
- Note that this required the use of the MLHFM table that had g/s in it and not just raw values - this could be totally wrong, but it's a place to start
- Later, I scaled MAF down one more time by the same 0.98 using the same technique as above and called it Outing
- Notably, I chose to inflect a little earlier - Down around 120 g/s - But I did NOT keep this change (see next bullet)
-- What I did instead of keeping the change was to keep the same upper value (the very highest value was still, effectively 0.96 of its original value)
-- I restored the 120-130 g/s range to what it was before and choosing the ~130 or 140 point for the new deflection.

### Result
- msdk_w and mshfm_w diverged again
- fra_w is dead-on - Does this mean the MAF scaling is getting better?
- I still need to drive the car with the very latest changes where the MLHFM g/s graph was changed to restore 120-130 g/s behavior but that had the second drop in MLHFM at top

## 2026-02-08 - KFMIOP Load Axis Increased

### Reason
- Increasing load axis due to larger turbo

### Change
- Increased load axis for KFMIOP to match the previously good tune
- Increased Z axis values in KFMIOP to match that file too, which mostly matched the community tune v1 file

### Result
- The car appeared to run significantly better
- The throttle did close, but that was right at the end
- msdk_w and mshfm_w diverged again, but after the divergence, they tracked in the same direction -- this might be good

## 2026-02-07

### Reason
- I forgot to enable left-foot braking
- Rev limiter was still 6800 - needed to increase NMAXOG

### Change
- NWPMBBR - set to max (minimum RPM - for left-foot braking)
- VWPMBBR - set to max (minimum speed - for left-foot braking)
- NMAXOG - set to 7000

### Result
- Rev limiter seems higher, but Engine Torque follows rlmax_w until 5,300 (good behavior) before switching to follow rlsol_w (meh behavior)
- This may be due to KFMIOP limitations - I may need to increase the load axis

## 2026-02-05 - KFLDRL BACK to 0 again and raised torque limiters

### Reason
- KFLDRL should stay at zero for baselining--it was a mistake to change it so soon
- LDRXN and KFLDHBN were probably limiting throttle plate angle due to higher boost

### Change
- Reset KFLDRL back to zero again
- Raised LDRXN to keep it from limiting throttle (outside of reach of the turbo for now)
- Raised KFLDHBN to keep it from limiting throttle (outside of reach of the turbo for now)

### Result
- Great success!
- msdk_w and mshfm_w divergence happened at a higher RPM (around 5,500) (I'm not sure why it was different.)
- Throttle plate did not close on me
- fra_w was better today (.912) than yesterday (.873), but still not great.

## 2026-02-04 - KFLDRL back to stock

### Reason
- KFLDRL had been zero for baselining. Set to stock for further characterization.

### Change
- Reset KFLDRL back to stock (guidance from nefmoto)

### Result
- Did not Run this yet
- Advice from nefmoto superceded this change

## 2026-02-03 — MLHFM correction

### Reason
- Original MLHFM scaling was based on approximate housing measurements
- Housing diameters were re-measured more accurately
- Car was not idling correctly

### Change
- Updated MLHFM using corrected MAF housing dimensions by running MAFADJUST.exe
- I used 60 and 73 as my inputs. I believe I underestimated the inner diameter of the old housing. This yielded a larger initial MLHFM value.
- Also updated TVUB - Injector latency. Copied this from previous tunes.

### Result
- The car idles! I need to drive it. Log for this is Initial.csv.
- The car runs OK, too. Not fast, and the throttle closes at higher RPM, but it's soft and reasonable. First_Drive.csv is the log.

## 2026-02-03 — Initial Setup

### Changes
- Starting over from stock
- Copied the MLHFM output from MAFADJUST.exe
- Adjusted top speed limiter to 200 mph or higher (effectively disable it) VMAX[NB, PNG, and NIV set to 300]
- Adjusted rev limiter to 7,000 RPM NMAX (Was 6800, which was the limiter)
- Adjusted rev limiter warning to 7,300 RPM NMAXF (called Fault Detection - Was 7100, so I kept it 300 above NMAX)
- Disabled SAI (Step 1) MSLUB = 0
- Disabled SAI (Step 2) MSLBAS = 0
- Disabled Catalyst Heating FKHABMN = 0
- Copied values for fuel injector scaling KRKTE
- Set KFLDRL = 0 according to fknbrkn at nefmoto
- Set NDLDRAPU = 9999 according to fknbrkn at nefmoto (to avoid underboost issues)
- Disabled anti-judder KFDMDARO = 100 at highest axis load
- Copied LAMFA from previous file (this is driver requested LAMBDA)

### Result
- 108 -> 2474 MLHFM did not run the car at all. This was the original output of the calculator. I measured the pipes again, and I think I came up with a better measurement.


KFLAMKRL - sset to 10.80 to target rich target under knock (Undid this. bad.)