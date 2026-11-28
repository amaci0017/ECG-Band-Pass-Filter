# ECG-Band-Pass-Filter
This is a small script that loads a real sample ECG recording, cleans it up with a digital band-pass filter, and saves two plots: the signal before/after filtering, and the filter's frequency response.
# Why o.5-40 Hz: 
Things like breathing or the patient shifting slightly cause a baseline wander. This shows up as very low-frequency content (below 0.5Hz).
High-frequency buzz from muscle twitches, electrical interference from the power grid, etc show up as very high-frequency content (above 40Hz).
# Requirements
-Python 
-numpy
-scipy
-matplotlib
