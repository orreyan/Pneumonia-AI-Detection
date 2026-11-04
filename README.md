# Pneumonia Detection with a CNN and Prolog Rules

A university project for a Programming Paradigms course. It detects pneumonia in chest X-ray images with a **convolutional neural network** built in TensorFlow/Keras, then passes the result to a **Prolog** rule base that returns a short recommendation. The project is built to show procedural, object-oriented, and logic programming working together in one system.

---

## Technology

| Area | Technology |
| --- | --- |
| Languages | Python 3, Prolog |
| Machine Learning | TensorFlow / Keras |
| Logic Engine | SWI-Prolog |
| Evaluation | scikit-learn, NumPy |
| Interface | Streamlit |
| Dataset | [Chest X-Ray Images (Pneumonia), Kaggle](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia) |

---

## How It Works

1. **Preprocessing.** X-ray images are loaded from the dataset folders, converted to grayscale, resized to 150 x 150, normalised, and augmented with Keras `ImageDataGenerator`.
2. **Classification.** A CNN outputs the probability that the image shows pneumonia.
3. **Reasoning.** The prediction (`yes` or `no`) is sent to SWI-Prolog, which applies the rules in `rules.pl` and returns advice.
4. **Evaluation.** Predictions on the test set are scored with a classification report (precision, recall, F1) and a confusion matrix.

---

## Model Architecture

`PneumoniaClassifier` in `src/model.py` wraps a Keras `Sequential` model:

| Layer | Details |
| --- | --- |
| Input | 150 x 150 x 1 (grayscale) |
| Conv2D + MaxPooling | 32 filters, 3 x 3, ReLU |
| Conv2D + MaxPooling | 64 filters, 3 x 3, ReLU |
| Conv2D + MaxPooling | 128 filters, 3 x 3, ReLU |
| Flatten + Dense | 128 units, ReLU |
| Dropout | 0.5 |
| Output | 1 unit, sigmoid |

Trained with the Adam optimiser and binary cross-entropy loss.

---

## Programming Paradigms

| Paradigm | Where it appears |
| --- | --- |
| Procedural | Data loading, augmentation, and the test script run as a sequence of steps |
| Object-Oriented | `PneumoniaClassifier` holds model building, training, evaluation, and prediction |
| Logic | `rules.pl` maps the model's output to a recommendation |
| Event-Driven | The Streamlit interface reacts to image uploads and button clicks |

---

## Project Structure

```
src/
  model.py              CNN classifier class
  evaluation.py         Classification report and confusion matrix
  prolog_interface.py   Runs SWI-Prolog queries from Python
  rules.pl              Prolog recommendation rules
  test.py               Loads a saved model and evaluates it on the test set
Evaluation & Documentation.docx   Project report
requirements.txt
```

---

## Sample Output

| Image | Probability | Prediction | Advice |
| --- | --- | --- | --- |
| person1_virus_6.jpeg | 0.89 | Pneumonia | Further medical attention is advised. |
| person2_bacteria.jpeg | 0.12 | Normal | Continue regular monitoring. |

---

## Running Locally

Requires Python 3.10 or later and [SWI-Prolog](https://www.swi-prolog.org/Download.html) (the `swipl` command must be on your PATH).

```bash
git clone https://github.com/orreyan/Pneumonia-AI-Detection.git
cd Pneumonia-AI-Detection
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Download the dataset from Kaggle and place it at `data/chest_xray/`, then evaluate a trained model:

```bash
python src/test.py
```

The trained model is expected at `saved_models/pneumonia_model.h5`.

---

## Limitations

- Binary classification only (Normal vs Pneumonia).
- Trained on a single dataset, so accuracy may drop on X-rays from other sources.
- The Prolog rules are intentionally simple.
- Runs locally only.

This is an academic project and is not a medical device. It must not be used for real diagnosis.

---

## Author

**Reyan Fethi**
