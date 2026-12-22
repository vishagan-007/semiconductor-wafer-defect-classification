# Wafer Defect Classification

Semiconductor wafer-map defect classes · WM-811k augmented & preprocessed · results from the “ML PROJECT” notebook

Best model

Random Forest

100 trees · 32×32 grayscale pixels

Validation accuracy

46.67%

42 of 90 correct

Test accuracy

53.33%

48 of 90 correct · chance is 11.1%

Classes · models compared

9 · 5

DT, RF, KNN, Naive Bayes, HOG+RF

## Model comparison

Validation accuracy, 90 images. Dashed line = random guessing (1 in 9).

Random Forest

46.67%

Decision Tree

34.44%

Naive Bayes

31.11%

KNN

22.22%

## Pixels vs HOG features (Random Forest)

Hand-crafted HOG features did worse than raw pixels on both splits.

Validation Test

## Per-class performance

Pick a model, split and metric. Each class has only 10 images, so every image moves a score by 10 points.

Center

0.48

Donut

0.70

Edge-Loc

0.26

Edge-Ring

0.47

Loc

0.14

Near-full

0.95

Random

0.74

Scratch

0.24

none

0.20

Random Forest (validation): accuracy 46.67%, macro F1 0.46. Best class Near-full, weakest Loc.

Show table

| Class | Precision | Recall | F1 |
| --- | --- | --- | --- |
| Center | 0.45 | 0.50 | 0.48 |
| Donut | 0.70 | 0.70 | 0.70 |
| Edge-Loc | 0.23 | 0.30 | 0.26 |
| Edge-Ring | 0.57 | 0.40 | 0.47 |
| Loc | 0.25 | 0.10 | 0.14 |
| Near-full | 0.91 | 1.00 | 0.95 |
| Random | 0.78 | 0.70 | 0.74 |
| Scratch | 0.20 | 0.30 | 0.24 |
| none | 0.20 | 0.20 | 0.20 |

## Confusion matrix · Random Forest

Rows are the actual defect, columns the prediction. Outlined cells are correct predictions.

Center

Donut

Edge-Loc

Edge-Ring

Loc

Near-full

Random

Scratch

none

Center

5

2

0

0

0

0

0

2

1

Donut

0

7

1

0

2

0

0

0

0

Edge-Loc

2

0

3

2

0

0

2

0

1

Edge-Ring

1

0

0

4

0

0

0

3

2

Loc

2

0

3

0

1

0

0

3

1

Near-full

0

0

0

0

0

10

0

0

0

Random

0

1

0

0

0

1

7

0

1

Scratch

1

0

3

1

0

0

0

3

2

none

0

0

3

0

1

0

0

4

2

Predicted class → · rows: actual class

42 of 90 correct (46.67%). Most common mistake: actual none predicted as Scratch (4 of 10).

## Where the model looks

Random Forest feature-importance map (each pixel of the 32×32 image) and sample test predictions from the notebook.

Heatmap of Random Forest feature importance across the 32 by 32 pixel grid

Feature importance map

First ten test wafer images with actual and predicted labels

First 10 test images: 7 of 10 predicted correctly

## Dataset & pipeline

Balanced classes: 4,500 train, 2,700 validation and 1,800 test images exist. The notebook used a small subset.

Train 450

90

90

Train: 50 per class Validation: 10 per class Test: 10 per class

1. **1 · Load** 224×224 RGB PNGs, 9 classes
2. **2 · Preprocess** Grayscale, resize to 32×32, scale to 0–1
3. **3 · Features** 1,024 flattened pixels (HOG: 324)
4. **4 · Train** DT, RF, KNN (k=5), Gaussian NB
5. **5 · Evaluate** Validation, then test on best model

## Takeaways

Read from the numbers above.

- **Near-full is easy** (F1 0.95 on both splits) and Random and Donut are decent. Loc, Edge-Loc and “none” are the weak spots.
- **Loc scored 0.00 on the test set.** It was mistaken for Scratch, “none” and Center.
- **More trees and depth changed nothing.** The tuned forest (200 trees, depth 20) also got 46.67%.
- **Test beat validation** (53% vs 47%), but with 90 images each, that gap is within noise.
- **Biggest lever is data.** Only 10% of the train images and 3% of the evaluation images were used. Using all images, or a CNN, is the likely next step.