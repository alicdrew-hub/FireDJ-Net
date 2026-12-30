# FireDJ-Net: Fire Dual-Judgment Network

**FireDJ-Net: Dual Judgment of Spectral Indices and Image Features with Semi-Automatic Label Generation for Bi-Temporal Burned Area Segmentation**

Junho In, Manik Das Adhikari, Sang-Guk Yum, Minsoo Park\*
\* Corresponding author

## Abstract

Accurate burned area mapping is central to wildfire damage assessment and recovery planning. Burned areas are difficult to map where they form small, fragmented patches and where bare land, croplands, and shadows spectrally resemble them. Two limitations remain: public high-resolution datasets cover only a few regions, and wildfire-specific models rely on learned image features, with spectral indices used at most as additional inputs. Using 24 wildfire events in Korea, we constructed a dataset through a semi-automatic labeling procedure in which an initial mask delineated on the Sentinel-2 dNBR is refined by clustering NDVI and dNDVI from 3 m PlanetScope imagery. For four events, Dice coefficients against reference masks from 25 cm aerial orthophotos ranged from 0.725 to 0.846. We also propose the Fire Dual-Judgment Network (FireDJ-Net), a bi-temporal model whose judgment head combines an index-based and an image-based judgment per pixel. On four test events, FireDJ-Net achieved a mean intersection over union (mIoU) of 0.7612, whereas the best of nine comparison models obtained 0.7278. The mIoU decreased to 0.7369 without the judgment head and to 0.7316 when the indices were provided as input channels, indicating that combining indices with image features at the decision stage is more effective than providing them as inputs. FireDJ-Net obtained the highest burned-class IoU when trained separately on the public CEMS, SBAD, and FLOGA datasets. Together, the labeling procedure and FireDJ-Net provide a practical framework for burned area mapping in regions lacking public burned area labels, supporting wildfire damage assessment and recovery planning.


## System Requirements
All experiments were conducted under the following hardware and software configuration:

### Hardware Environment
* Workstation: 
* CPU: 
* Memory:
* GPU: 
* Storage: 
* Operating System:
### Software Environment
* Python: 
* PyTorch:
* TensorFlow: 
* scikit-learn:

## 1. Preparation
Coming soon

## 2. Dataset
Coming soon

## 3. Training
Coming soon

## 4. Evaluation
Coming soon

## 5. Citation
Coming soon
