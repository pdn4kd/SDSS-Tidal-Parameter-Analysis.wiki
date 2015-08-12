Welcome to the SDSS-Tidal-Parameter-Analysis wiki!

Currently the best option (it actually works) is the MaskStable release. Once segmentation masking is fixed, that will be faster/more stable.

There are lots of dependencies, and code is currently rather fragile/assumes that you're only working with certain subsets of SDSS data. Making it work with a greater variety is a long term goal, assuming that tidal images are worth sticking with.

The present fit paths are DR7 vs S82 and classic (GALAPAGOS-derived) vs segmasks. Stripe 82 images are put on a 1000 count light platform (they default at 0) to be made the same as Data Release 7.

SExtractor runs:
* Initial: min area 25 pix, threshold 3 sigma (same as cold)
* Cold: min area 25 pix, threshold 3 sigma
* Fake hot (not used): min area 5 pix, threshold 1.8 sigma
* Hot (actual): min area 5 pix, threshold 1.3 sigma
* Seg: min area 5 pix, threshold 1.3 sigma (same as hot)

Classic Masking:
0. Note galaxy's Kron radius in initial run.
1. Start with cold run, +- 5 pixels of center is our galaxy.
2. If in 2.5 Kron radii of center and star class >= 0.9, fit with a PSF.
3. If in 2.5 Kron radii of center and star class < 0.9, fit with a sérsic profile.
4. If outside 2.5 Kron radii of center and star class >= 0.9, mask to 1.5 of object's Kron radius.
5. If outside 2.5 Kron radii of center and star class < 0.9, mask to object's Kron radius.
6. Next hot run, ignore objects in 2.5 Kron radii of center and 5 pixels of a cold run.
7. Ignore the object +- pixels of the center (it's our galaxy).
8. If in 2.5 Kron radii of center and star class >= 0.9, mask to 1.5 of object's Kron radius. (does not appear to actually mask)
9. If outside 2.5 Kron radii (and not otherwise matched), mask to object's Kron radius.

Segmentation Masking:
0. If aperture is in 5 pixels of center, that's our galaxy.
1. Set the value of the galaxy's segmask to 1.
2. Set all other segmasks to 0.

Yes, this is a student project by people without strong backgrounds in CS. We're very receptive to coding/design advice.