Palm Print Recognition
CYSE 304 Biometric Authentication - Topic 8: Palm Print / Hand Geometry
* Group Members: 
Noor Almaskari 2317576 
Jenan Al-Senaidi 2316625 

* Description 

Palm Print Recognition is a biometric technology used to identify or verify a person using the unique lines and texture of their palm.

Every person has different palm patterns, which makes palm recognition useful for identifying individuals.

How Does It Work?

Our Palm Print Recognition system works through the following steps:

1. Image Acquisition: The system captures an image of the person’s palm.
2. Region of Interest (ROI): The system crops the center area of the palm and resizes it to 128 × 128 pixels.
3. Brightness Normalization: The system adjusts the brightness of the image to improve its quality.
4. Feature Extraction: Gabor filters are applied at four different angles to detect the important palm lines and patterns.
5. Binary Code Generation: The extracted features are converted into binary code (0s and 1s).
6. Matching: The system compares two binary codes using Hamming Distance to measure their differences.
7. Final Decision: If the distance is below the selected threshold, the system displays ACCEPT. Otherwise, it displays REJECT.

Tools and Technologies

* HTML
* CSS
* JavaScript
* Python (optional)
* OpenCV (optional)
* NumPy (optional)

How to Run the Project

1. Download or clone the project repository.
2. Open code/palm_demo.html using Google Chrome or Microsoft Edge.
3. Enroll: Select a palm image and click “Enroll this palm”.
4. Verify: Select another palm image and click “Verify”.
5. Read the result:
    * ACCEPT: The palm belongs to the same person.
    * REJECT: The palm belongs to a different person.
6. Use the Threshold slider to change the decision limit.

Dataset

* Source: [Add dataset name and link]
* License / Usage: [Add dataset usage terms]
* The dataset images are not uploaded to this repository.

Sample Output

* ACCEPT: The system identifies the palm as belonging to the same person.
* REJECT: The system identifies the palm as belonging to a different person.


