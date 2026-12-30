# Glomeruli segmentation in kidney tissue

Glomeruli are the filtering units of the kidney. This project finds them, pixel by pixel, in 1024 × 1024 microscope patches. It was made for a university AI challenge scored with the Dice coefficient.

Group: Imad Asennane and Yaye Fatou Lam.

## Method

- **Part 1:** five experiments on the first data received, from a U-Net written by hand to a U-Net with a ResNet34 encoder pretrained on ImageNet.
- **Part 2:** the best recipe trained on full-resolution crops, with one slide and one patient kept out for the test. The full data set has 462 images.

## Results

| Part 1 run | Best validation Dice |
|---|---|
| 1. U-Net, constant learning rate | 0.738 |
| 2. Cosine learning rate, 120 epochs | 0.884 |
| 3. Stronger augmentation | 0.922 |
| 4. Pretrained ResNet34 encoder | 0.946 |
| 5. Two learning rates | 0.944 |

| Part 2 model | Images | Dice |
|---|---|---|
| Validation | | 0.946 |
| **Test, all** | 65 | **0.906** |
| Test, `hubmap` slide | 59 | 0.934 |
| Test, patient with acute kidney injury | 6 | 0.645 |

On the test images, 205 of 230 glomeruli are found, with 40 extra blobs predicted. A glomerulus counts as found if at least one of its pixels is predicted, which is lenient.

**Limits**

- The model does not generalise to the patient with acute kidney injury.
- Part 1 is split by image, not by slide, and its validation set has 7 images: its scores are optimistic.
- One validation slide also appears in the training set with another stain, so the validation score is optimistic too.
- The final model, retrained on all the images, has no measured score. The 0.906 belongs to the model trained without the test slides.
- No test was made on a stain never seen in training.

## Run it

The notebook was written for Google Colab with a GPU and reads the challenge data from Google Drive. The data and the trained weights are not included. It needs `torch`, `torchvision`, `opencv-python`, `numpy` and `matplotlib`.

The saved outputs come from the original run. Only the text was corrected afterwards; the code is unchanged.
