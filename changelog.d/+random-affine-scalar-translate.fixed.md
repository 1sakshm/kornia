`RandomAffine` and `AffineGenerator` now read a scalar `translate=t` as `(t, t)`, so both axes shift by up to `t` of the image size; it previously never shifted horizontally.
