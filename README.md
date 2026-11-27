Automated Video-Based Infrastructure Damage Detection and Repair Recommendation System
The scope of this project is to create an automated system capable of discovering the damage of infrastructures like bridges, the size and severity of the defect and recommending an appropriate repair procedure using UAV video.
The initial step involves first from drones to acquire videos of the bridge beams, columns, and other bridge surface footage. Then, the videos are processed using FFmpeg and OpenCV to extract the individual frames of videos. Every frame extracted goes through Mission Planner software to get geotagged with the real-world coordinates such as latitude, longitude and altitude. The images then go through various steps of pre-processing, such as removals of
duplicated frames, quality assessment to remove bad or blurred frames, resizing, normalization, and noise reduction,
to enhance the quality.
After the preprocessing stage, the images are then fed into the Damage Detection and Segmentation Module. In this module, the pixels of structural defects can be segmented with the aid of the deep learning model called U-Net architecture. The model, that is trained with labelled images and respective segmentation masks of multiple datasets
like Crack500 and other datasets, recognises the defect in an image based on the features learnt and extract the cracks.
Post defect detection, the Damage Quantification Module utilizes image processing algorithms to identify features. Based on these features, crack measurements such as width, length, and density are determined. Approximate size and feature estimation of the defect is then performed through regression techniques.
The extracted features are subsequently passed to the Severity Estimation Module, where machine learning algorithms, Random Forest is considered to classify damage into different severity levels. Finally, the RepairRecommendation Module suggests appropriate maintenance methods based on the identified defect and its
estimated severity.
The final system generates a structured inspection report containing detected defects, segmentation masks, damage measurements, severity classifications, and recommended repair approaches. Quantitative results are stored in a csv
file. Overall, the project combines UAV-based image acquisition, U-Net segmentation, regression-based damage quantification, and Random Forest-based severity estimation to develop an automated infrastructure inspection
and decision-support system. 
