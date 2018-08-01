# Fast Global Registration
(Qian-Yi Zhou, Jaesik Park, Vladlen Koltun, Intel Labs)

The algorithm operates on candidate matches that cover the surfaces. A single objective is optimized to align the surfaces and disable false matches. The objective is defined densely over the surfaces and the optimization achieves tight alignment with no initialization.No correspondence updates or closest-point queries are performed in the inner loop. 

Consider two point sets **P** and **Q**. Our task is to find a rigid transformation T that aligns **Q** to **P**. Our approach optimizes a robust objective on correspondences between **P** and **Q**. These correspondences are established by rapid feature matching that is performed before the objective is optimized. 




