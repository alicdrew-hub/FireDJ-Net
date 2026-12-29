# FireDJ-Net: Fire Dual-Judgment Network

**FireDJ-Net: Dual Judgment of Spectral Indices and Image Features with Semi-Automatic Label Generation for Bi-Temporal Burned Area Segmentation**

Junho In, Manik Das Adhikari, Sang-Guk Yum, Minsoo Park\*
\* Corresponding author

## Abstract

As wildfires grow in frequency and scale, rapid and accurate mapping of burned areas has become central to damage assessment and the allocation of recovery resources. In Korea, however, small fires occur in complex terrain where bare land, croplands, and shadows are spectrally similar to burned areas, and two limitations hinder accurate mapping: no public high-resolution burned area dataset is available for training and evaluation, and existing wildfire-specific models rely on learned image features, with spectral indices used at most as additional inputs. This study addresses these limitations on both the dataset and model sides. We constructed a dataset of 24 Korean wildfire events from 2017 to 2025 through a semi-automatic labeling procedure in which an initial mask delineated on the Sentinel-2 dNBR is refined by the clustering of NDVI and dNDVI from 3 m PlanetScope imagery. For four events, the Dice coefficients between the constructed labels and reference masks derived from 25 cm aerial orthophotos ranged from 0.725 to 0.846. We also propose the Fire Dual-Judgment Network (FireDJ-Net), a bi-temporal model whose judgment head combines an index-based judgment and an image-based judgment for each pixel. On the four test events evaluated against the orthophoto-based reference masks, FireDJ-Net achieved a scene-averaged mean intersection over union (mIoU) of 0.7612, whereas the best of nine comparison models obtained 0.7278. The mIoU decreased to 0.7369 when the judgment head was removed and to 0.7316 when the spectral indices were instead provided as input channels. When trained and evaluated separately on the public CEMS, SBAD, and FLOGA datasets, FireDJ-Net also obtained the highest IoU of the burned class. These results show that combining spectral indices with image features at the decision stage is more effective than providing the indices as inputs. The labeling procedure and the dataset, which will be publicly released, provide a basis for training and evaluating burned area mapping models under Korean conditions.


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
