# panorama-stitching

Stitch 8 phone photos into a wide panorama.

## Techniques

Spherical warping (`PyRotationWarper`), SIFT, FLANN + Lowe ratio, RANSAC homography, alpha feather blending, `align_drift` correction.

I warped each phone photo onto a sphere with `PyRotationWarper`, then stitched them pairwise: SIFT features, FLANN matching, Lowe ratio test, RANSAC homography. When warping would crop edges I padded the canvas first, then alpha-feathered column overlaps to hide seams. After chaining all eight images left to right, I ran `align_drift` — Harris corners plus a corrective homography — to straighten cumulative warp error and cropped empty bands.

## Run

```bash
pip install -r requirements.txt
jupyter notebook main.ipynb
```

Eight source photos are in `data/1.jpg` … `data/8.jpg`.

## Results

### Full pipeline

![panorama](docs/panorama_full.png)

### Without feathering

![no feather](docs/panorama_no_feather.png)

### Without drift alignment

![no align](docs/panorama_no_align.png)

Feathering hides seams; `align_drift` straightens cumulative warp error.

## Credits

Task idea from [mshamrai](https://github.com/mshamrai).
