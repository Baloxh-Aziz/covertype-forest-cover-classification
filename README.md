# Forest Cover Type Classification: Decision Tree vs Random Forest

Multi-class classification on the UCI **Covertype** dataset: predict the forest cover type of a 30 m × 30 m cell from cartographic features only. Two algorithms, a Decision Tree and a Random Forest, are implemented, evaluated and compared.

## Dataset
- **Source:** [UCI Covertype](https://archive.ics.uci.edu/dataset/31/covertype) (Roosevelt National Forest, Colorado)
- **Size:** 581,012 records, 54 features, 1 target, no missing values
- **Features:** 10 numeric (elevation, aspect, slope, distances to water / roads / fire points, hillshade at 9am / noon / 3pm), 4 one-hot wilderness areas, 40 one-hot soil types
- **Target:** `Cover_Type`, 7 classes (Spruce/Fir, Lodgepole Pine, Ponderosa Pine, Cottonwood/Willow, Aspen, Douglas-fir, Krummholz)
- The raw file `covtype.data.gz` has no header, so column names are added from the UCI documentation (`covtype.info`).
- The classes are imbalanced (Lodgepole Pine and Spruce/Fir make up about 85% of the data), so macro-averaged metrics are reported next to accuracy.

## Approach
1. Load the data and add column names
2. Stratified 70/30 train/test split (`random_state=42`)
3. Train a Decision Tree and a Random Forest (100 trees) on the same split
4. Evaluate with accuracy, macro precision / recall / F1, weighted F1, per-class report and training / prediction time
5. Visualise: normalised confusion matrices, overall metrics bar chart, per-class F1 chart
6. Compare the two models and conclude

## Results

| Model | Accuracy | Macro F1 | Weighted F1 | Train time | Predict time |
|---|---|---|---|---|---|
| Decision Tree | 0.936 | 0.900 | 0.936 | ~5 s | ~0.1 s |
| Random Forest | 0.951 | 0.919 | 0.950 | ~41 s | ~3.2 s |

- Random Forest is more accurate and has a higher F1 in all 7 classes.
- Both models find the rare classes (Cottonwood/Willow, Aspen) harder than the large ones.
- The Decision Tree is about 8× faster to train and 30× faster to predict, and is easier to interpret.

Timings depend on the machine (these were measured on a 2-core cloud container).

## Run it
1. Download `covtype.data.gz` from the [UCI page](https://archive.ics.uci.edu/dataset/31/covertype) and put it next to the notebook (on Google Colab, the first cell asks you to upload it).
2. Install the requirements: `pip install pandas numpy matplotlib scikit-learn jupyter`
3. Open `Lab_Exam_02_Covertype_DT_vs_RF.ipynb` and run all cells.

## Files
- `Lab_Exam_02_Covertype_DT_vs_RF.ipynb`: executed notebook with code, outputs, charts and conclusion
- `README.md`: this file

## Tech stack
Python, pandas, NumPy, scikit-learn, Matplotlib
