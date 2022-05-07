# Introduction
The camera report downlinks fragments of a JPEG image so that we could reconstruct the image taken by the onboard optical sensor on the ground. Its start flag is 42 (2A in hex). After this flag comes the 1-byte image serial number and the 4-byte fragment number. The fragment number would increment by 1 for each camera report since each report is carrying another fragment of the original image. After this is the main content of the image fragment. This part is usually 64 bytes in length. Typically the number of bytes in the original image is not a multiple of the number of bytes in one image fragment, so the last fragment of an image will be shorter than the others. The camera report for that fragment will be correspondingly shorter. To support this variable-length structure, a deque is used to hold the camera report, similar to the normal report.

# Camera Report Structure
*Format for downlinked data.*

| Index              | Data                    | 
| ------------------ | ----------------------- | 
| 0                  | 42 (flag in decimal).   |
| 1                  | Image Serial Number     |
| 2-5                | Fragment Number         |
| 6-report.size()-1. | Fragment Content        |
