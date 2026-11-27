# IIRM-Net: Intra- and Inter-Relation Modeling Network for Food Segmentation in Multi-Foreground Scenarios

This repository is the official implementation of the paper **"IIRM-Net: Intra- and Inter-Relation Modeling Network for Food Segmentation in Multi-Foreground Scenarios"**. The source code will be made publicly available upon the paper's acceptance.

## Overview

Food semantic segmentation assigns a food category to every pixel of an image and supports applications such as nutrition analysis and dietary monitoring. In scenes that contain multiple food categories, three difficulties appear repeatedly. Regions that belong to the same category can be spatially disconnected and can look quite different from each other. Visually similar categories are easily confused. Adjacent ingredients often meet along weak boundaries, which makes exact contours hard to localize. Existing segmentation models aggregate contextual features, but they do not model the relationships needed to keep predictions consistent across disconnected regions or to separate co-occurring categories.

<img src="pic/intro.png" width="900" alt="Comparison of segmentation paradigms">

IIRM-Net addresses these problems by adding three components to a mask-classification framework.

- **Adaptive-distance Dependency Block (AdDB).** AdDB uses a state-space formulation to model long-range spatial dependencies with computational complexity linear in sequence length. It exchanges information among mask queries, which helps the model produce consistent predictions across disconnected regions of the same category. The linear formulation also keeps the decoder small: the AdDB-based decoder uses 7M parameters, compared with 21M for the standard Transformer decoder.
- **Category Correlation Modeling (CCM).** CCM learns category co-occurrence priors and incorporates them into query refinement and mask classification. Evidence for one category can therefore inform the prediction of a semantically related category, which helps separate visually similar food categories.
- **Contextual-geometric Boundary Supervision (CgBS).** CgBS combines direct boundary prediction with supervision derived from expanded ground-truth edges (Enhanced Edge GT). The supervision covers contours and their surrounding neighborhoods, which improves delineation where adjacent categories have weak visual transitions.

<img src="pic/model.png" width="900" alt="IIRM-Net architecture">

## Results

All numbers are percentages. Bold marks the best result, and "--" marks results that are unavailable.

### Comparison with state-of-the-art methods

<img src="pic/vis.jpg" width="900" alt="Qualitative comparison">

<table>
  <tr>
    <th rowspan="2">Method</th>
    <th rowspan="2">#Params.</th>
    <th rowspan="2">FLOPs</th>
    <th colspan="3">FoodSeg103</th>
    <th colspan="3">UECFoodPix Complete</th>
    <th colspan="3">Food50Seg</th>
  </tr>
  <tr>
    <th>mIoU</th><th>aAcc</th><th>mAcc</th>
    <th>mIoU</th><th>aAcc</th><th>mAcc</th>
    <th>mIoU</th><th>aAcc</th><th>mAcc</th>
  </tr>
  <tr><td>Mask2Former</td><td>215M</td><td>403G</td><td>51.37</td><td>85.91</td><td>62.85</td><td>68.39</td><td>89.34</td><td>78.68</td><td>92.77</td><td>96.45</td><td>96.17</td></tr>
  <tr><td><b>IIRM-Net (ours)</b></td><td>203M (−5.6%)</td><td>377G (−6.4%)</td><td><b>52.87</b></td><td><b>86.40</b></td><td><b>64.39</b></td><td><b>70.12</b></td><td><b>89.78</b></td><td><b>81.32</b></td><td><b>93.32</b></td><td><b>96.70</b></td><td><b>97.74</b></td></tr>
</table>

### Ablation study

The baseline is Mask2Former without the three proposed components. ✓ marks a module that has been added.

<table>
  <tr>
    <th colspan="3">Module</th>
    <th colspan="3">FoodSeg103</th>
    <th colspan="3">UECFoodPix Complete</th>
    <th colspan="3">Food50Seg</th>
  </tr>
  <tr>
    <th>CgBS</th><th>CCM</th><th>AdDB</th>
    <th>mIoU</th><th>aAcc</th><th>mAcc</th>
    <th>mIoU</th><th>aAcc</th><th>mAcc</th>
    <th>mIoU</th><th>aAcc</th><th>mAcc</th>
  </tr>
  <tr><td></td><td></td><td></td><td>51.37</td><td>85.91</td><td>62.85</td><td>68.39</td><td>89.34</td><td>78.68</td><td>92.77</td><td>96.45</td><td>96.17</td></tr>
  <tr><td>✓</td><td></td><td></td><td>51.84</td><td>86.14</td><td>63.21</td><td>69.04</td><td>89.41</td><td>78.94</td><td>92.78</td><td>96.51</td><td>96.56</td></tr>
  <tr><td></td><td>✓</td><td></td><td>52.26</td><td>86.31</td><td>64.10</td><td>69.11</td><td>89.63</td><td>79.01</td><td>92.88</td><td>96.41</td><td>97.07</td></tr>
  <tr><td></td><td></td><td>✓</td><td>52.24</td><td>86.02</td><td>64.38</td><td>68.70</td><td>89.37</td><td>79.95</td><td>93.04</td><td>95.79</td><td>97.43</td></tr>
  <tr><td>✓</td><td>✓</td><td></td><td>52.45</td><td>86.26</td><td>64.13</td><td>69.28</td><td>89.65</td><td>80.04</td><td>92.99</td><td>96.46</td><td>97.03</td></tr>
  <tr><td>✓</td><td></td><td>✓</td><td>52.21</td><td>86.16</td><td>64.17</td><td>69.09</td><td>89.77</td><td>79.81</td><td>93.05</td><td>96.30</td><td>97.42</td></tr>
  <tr><td></td><td>✓</td><td>✓</td><td>52.63</td><td>86.30</td><td>64.31</td><td>69.75</td><td>89.61</td><td>80.43</td><td>92.98</td><td>96.55</td><td>97.48</td></tr>
  <tr><td>✓</td><td>✓</td><td>✓</td><td><b>52.87</b></td><td><b>86.40</b></td><td><b>64.39</b></td><td><b>70.12</b></td><td><b>89.78</b></td><td><b>81.32</b></td><td><b>93.32</b></td><td><b>96.70</b></td><td><b>97.74</b></td></tr>
</table>

### Component-level analysis

**Decoder.** On FoodSeg103, the AdDB-based decoder reaches the best accuracy with the fewest parameters among the three decoder types.

| Decoder | #Params. | mIoU | aAcc | mAcc |
| --- | --- | --- | --- | --- |
| Transformer decoder | 21M | 51.37 | 85.91 | 62.85 |
| Mamba decoder | 13M | 41.51 | 82.74 | 54.35 |
| **AdDB-based decoder (ours)** | **7M** | **52.24** | **86.02** | **64.38** |

**CCM.** On FoodSeg103, CCM is compared with two feature-enhancement alternatives that do not model interactions among queries.

| Enhancement type | mIoU | aAcc | mAcc |
| --- | --- | --- | --- |
| Squeeze-excitation | 49.40 | 85.88 | 61.51 |
| Extended multi-scale | 51.08 | 86.20 | 63.01 |
| **CCM (ours)** | **52.26** | **86.31** | **64.10** |

**CgBS.** On FoodSeg103, *b-CgBS* applies the pooling layer before CgBS and *a-CgBS* applies it after. EE GT is the proposed Enhanced Edge Ground Truth, while GT refers to the original edge annotations.

| b-CgBS | a-CgBS | EE GT | GT | mIoU | aAcc | mAcc |
| --- | --- | --- | --- | --- | --- | --- |
| | ✓ | | ✓ | 51.41 | 86.01 | 62.89 |
| | ✓ | ✓ | | 51.68 | 86.02 | 62.97 |
| ✓ | | | ✓ | 51.62 | 84.94 | 63.11 |
| ✓ | | ✓ | | **51.84** | **86.14** | **63.21** |

### Behavior in multi-foreground scenes

**More foreground categories.** When FoodSeg103 test images are grouped by the number of distinct foreground categories, the mIoU gain over Mask2Former increases from 0.35 points for images with three categories to 2.43 points for images with six categories.

**Disconnected category regions.** Test images are grouped into (image, category) pairs according to the number of connected components in the ground-truth category mask. AdDB brings a larger gain on disconnected masks, and the gap between the two groups narrows from 2.47 points to 1.08 points.

| Model | Connected (n_k = 1) | Disconnected (n_k ≥ 2) |
| --- | --- | --- |
| Mask2Former | 52.45 | 49.98 |
| + AdDB | 52.96 | 51.29 |
| **IIRM-Net (ours)** | **53.30** | **52.22** |

**Co-occurring category pairs.** Category pairs are split by co-occurrence strength, measured by lift on the training set: pairs with lift ≤ 1.5 are weak co-occurring, and pairs with lift > 1.5 are strong co-occurring. The boundary error rate is the proportion of pixels of the two categories in a pair that are predicted as the other category.

| Model | Group | Error rate ↓ | IoU ↑ |
| --- | --- | --- | --- |
| Mask2Former | Strong | 11.84 | 49.60 |
| Mask2Former | Weak | 5.42 | 52.00 |
| **IIRM-Net (ours)** | Strong | **9.31** (↓2.53) | **52.28** (↑2.68) |
| **IIRM-Net (ours)** | Weak | **4.76** (↓0.66) | **53.07** (↑1.07) |

**Boundary quality.** Contact regions are bands of width equal to 1% of the image diagonal around boundaries between adjacent categories. B-IoU is Boundary IoU and BF is boundary F-score.

<table>
  <tr>
    <th rowspan="2">Dataset</th>
    <th rowspan="2">Model</th>
    <th colspan="3">Full test set</th>
    <th colspan="3">Contact regions</th>
  </tr>
  <tr>
    <th>mIoU</th><th>B-IoU</th><th>BF</th>
    <th>Acc</th><th>IoU</th><th>Confusion</th>
  </tr>
  <tr><td rowspan="4">FoodSeg103</td><td>Mask2Former</td><td>51.37</td><td>33.42</td><td>55.14</td><td>74.62</td><td>42.85</td><td>17.42</td></tr>
  <tr><td>+ CgBS (raw edge)</td><td>51.62</td><td>33.78</td><td>55.72</td><td>75.18</td><td>43.58</td><td>16.86</td></tr>
  <tr><td>+ CgBS (EE GT)</td><td>51.84</td><td>34.18</td><td>56.30</td><td>75.72</td><td>44.21</td><td>16.38</td></tr>
  <tr><td><b>IIRM-Net (ours)</b></td><td><b>52.87</b></td><td><b>35.48</b></td><td><b>57.85</b></td><td><b>77.05</b></td><td><b>46.65</b></td><td><b>14.25</b></td></tr>
  <tr><td rowspan="3">UECFoodPix Complete</td><td>Mask2Former</td><td>68.39</td><td>53.28</td><td>63.40</td><td>77.10</td><td>57.35</td><td>14.85</td></tr>
  <tr><td>+ CgBS (EE GT)</td><td>68.69</td><td>53.74</td><td>63.98</td><td>77.68</td><td>58.10</td><td>14.32</td></tr>
  <tr><td><b>IIRM-Net (ours)</b></td><td><b>70.12</b></td><td><b>55.16</b></td><td><b>65.35</b></td><td><b>79.55</b></td><td><b>60.72</b></td><td><b>12.40</b></td></tr>
</table>

### Generalization to ADE20K

| Method | mIoU | aAcc | mAcc |
| --- | --- | --- | --- |
| SETR | 47.51 | 83.77 | 59.21 |
| SegFormer | 50.10 | 82.36 | 61.77 |
| K-Net | 52.21 | 82.41 | 67.34 |
| SegMAN | 53.20 | -- | -- |
| JoDiffusion | 52.20 | -- | -- |
| Mask2Former | 54.96 | 84.19 | 68.55 |
| **IIRM-Net (ours)** | **55.75** | **85.01** | **68.96** |

## License

The model is licensed under the [Apache 2.0 license](LICENSE).

## Citation

We will provide the citation after the paper is published.
