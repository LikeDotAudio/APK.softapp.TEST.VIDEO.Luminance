# Development ideas: TEST.VIDEO.Luminance

Ideas that are visible in the code and its comments. This is not a plan. Roadmap items live only in the root `roadmap.htm` of the APK.audio monorepo; this code cites none.

## The split from the SPOG meter bench

The README says the app is split out of the SPOG test bench (`meter-input`). The idea: one instrument, one repository, one tile, usable inside SPOG or alone.

## The working reference

`PODS/POD.THIN/WEB.SPOG/src/editors/meter-input/edit-detector.ts` compares luma histograms and 48 sampled columns between frames, with a 0.4 s debounce. `PODS/POD.THIN/WEB.SPOG/src/editors/meter-input/controls.ts` sets the thresholds: Subtle 0.22, Normal 0.35, Hard 0.5.

The reference takes the larger of the histogram change and the column change. Its comment says why: a cut between two shots of similar brightness can hide from the histogram alone.

## A shared scaffold

The same drawing script serves several names. The direction it shows: give each tile a working shell first, then replace the simulated branch with the real input and the real arithmetic, repository by repository.

## Ideas the earlier pages stated

The first roadmap index named WebGPU acceleration and hardware probe integration. No code for either exists here.

## A declared topic

`display.json` reserves `APK.audio/Test/Luminance`. It points to a bus output that the code does not have yet.
