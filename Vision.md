### **LL2-1**
> * name: limelight-launche
> * ip: 10.99.99.x (dhcp)
> * use: apriltag
> * description: badusb
> * sw: 2024.5.0

### **LL2-2**
> * name: says broked boy on it
> * ip: unused
> * use: none
> * description: broked? fan doesn't work
> * sw: 2024.7 (6/25/2024 flashed)

### **LL2-3**
> * name: unused
> * ip: unused
> * use: none
> * description: microusb port is recessed and hidden
> * sw: ??

### **LL3-1**
> * name: unused
> * ip: unset
> * use: notes
> * description: coral
> * sw: 2024.9.1 (flashed 7/10/2024)

### **LL3-2**
> * name: limelight-pintake
> * ip: 10.3.2.10
> * use: notes
> * description: coral
> * sw: 2024.9.1 (flashed 7/8/2024)

### **LL3-3**
> * name: unused
> * ip: unset
> * use: notes
> * description: coral attached
> * sw: 2024.9.1 (flashed 7/10/2024)

### **LL3-4**
> * name: unused
> * ip: unset
> * use: apriltag only
> * description: badusb
> * sw: 2024.7.0 (flashed 6/25/2024)

### **LL3G-1**
> * name: limelight-launche
> * ip: 10.3.2.11
> * use: apriltag
> * description: 
> * sw: 2024.9.1 (flashed 7/8/2024)

## Limelight
* Docs - https://docs.limelightvision.io/docs/docs-limelight/getting-started/summary
* Firmware / Downloads - https://limelightvision.io/pages/downloads

## Photonvision
* Docs - https://docs.photonvision.org/en/latest/index.html
* Firmware / Downloads - https://github.com/PhotonVision/photonvision/releases
* Github - https://github.com/PhotonVision/photonvision/tree/master

## Vision Testing
**Models Tested using Limelight 2024.0 firmware**
* detect.tflite - from chiefdelphi ~80fps - good detection, no sideways source detection. Otherwise known as donut detector
* edgetpu.tflite - from cheifdelphi - kind of slow
* notes_b1.tflite - from limelight website ~30fps - good detection, no sideways source detection - https://downloads.limelightvision.io/images/notes_b1.tflite



| Robot  | HW  | HW Ver  | Camera            | Software Ver | Pipeline  | Model                                                                         | Resolution | FPS    | Target   | Date of test |
| ------ | --- | ------- | ----------------- | ------------ | --------- | ----------------------------------------------------------------------------- | ---------- | ------ | -------- | ------------ |
| Thing2 | LL3 | LL3     | LL3               | 2023.06      | Detection | https://www.chiefdelphi.com/t/spectrum-3847-build-blog-2024/447471/75         | 320x240    | 14 fps | note     | 2024-01-17   |
| Thing2 | LL3 | LL3     | LL3               | 2023.06      | Detection | https://www.chiefdelphi.com/uploads/short-url/Ao2uFtuW01nNlOSCEPgjnXL4ayS.zip | 320x240    | 4 fps  | note     | 2024-01-20   |
| Thing2 | Pi4 | Pi4-4Gb | 2x USB ArduCam GS | 2024.02      | AprilTag  | Built in 36h11 detector                                                       | 320x240    | 30     | AprilTag | 2024-01-10   |
