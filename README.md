Palm Print Recognition
CYSE 304 Biometric Authentication - Topic 8: Palm Print / Hand Geometry
Group Members: 
Noor Almaskari 2317576 [username]
Jenan Al-Senaidi 2316625 [username]
Description 
[username] The system identifies a person from the lines and texture of the palm.
1. Crop the center of the palm (ROI) and resize it to 128 x 128.
2. Normalize the brightness.
3.  Apply Gabor filters at 4 angles to find the palm lines.
4. Turn the result into a binary code (0s and 1s).
5. Compare two codes with the Hamming distance.
6. If the distance is below the threshold, ACCEPT. Otherwise, REJECT.
 Tools:
 HTML, CSS and JavaScript (website demo, no libraries)
Python [version], OpenCV [version], NumPy [version] (optional Python demos)
Browser: [Chrome or Edge, version]
How to Run
1. Download or clone this repository.
2. Open code/palm_demo.html in Chrome or Edge (double click).
3. Enroll: choose a palm image and click Enroll this palm.
4. Verify: choose another image and click Verify.
5. Read the result: ACCEPT (same person) or REJECT (different person).
6. Move the Threshold slider to change the decision limit.

Python version (optional):
pip install -r code/requirements.txt
python code/palm_simple.py

Dataset 
Source: [dataset name and link] 
License / usage: [copy the usage terms from the dataset website] 



Sample Output 
ACCEPT (same palm): 
REJECT (different palm):
