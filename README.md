# HPP_Data_Share
R script for pre-processing the HPP raw data

## Known data issue: Serbian ECR responses

In the Serbian ECR (attachment) data, the response option “Slažem se” (Agree) is coded 8, whereas the HPP codebook defines the scale as 1–7 (6 = Agree, 7 = Completely agree). Evidence: the [Serbian Qualtrics questionnaire](https://osf.io/download/n3dxk/) from the [Serbia project on OSF](https://osf.io/3ecwp/) numbers the seven ECR response options 1, 2, 3, 4, 5, 8, 7; the [HPP codebook](https://osf.io/download/qm3rw/) specifies 1–7 with 6 = Agree. The shared data contain 310 responses of 8 from 114 participants, all on non-reverse-coded items. The 14 reverse-coded ECR items also contain 673 missing responses, and no 0 values occur in the Serbian ECR data. The correct interpretation of these values has not been established.
