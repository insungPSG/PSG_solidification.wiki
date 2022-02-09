1. @ 2021 11 17 - EL

The tracking algorithm based on the James Munkres' variant of the Hungarian assignment algorithm is slow. 
Attempt to speed it up have not been very successful so far.

Implementing another tracking algorithm based on optical flow and k-nearest neighbours approach as in the Acat Mat paper.

@ 2021 11 22 - Insung

Uploaded a skeleton of tracking code on Insung branch. Needs to be improved (in terms of detection & tracking) but quite fast so far.

@ 2022 02 09 - Enzo

Implementing a second algorithm for tracking based on optical flow and KNN algorithm for tracking.

          Predict             Match
1. alg 1    Kalman flt       Hungarian alg
1. alg 2    OF + Kalman flt       KNN

Wrote the backbone of the knn algorithm, but need to sort out the boundary conditions, when a track goes out the image. Continue from line 520 dropletTracker

