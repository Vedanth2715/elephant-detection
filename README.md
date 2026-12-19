# Elephant Detection

An OpenCV and NumPy notebook that loads an elephant image, displays sample
RGB points, and creates two manual threshold masks.

## Files

- `Elephant-Detection-main/Elephant_Detection.ipynb` - notebook implementation
- `Elephant-Detection-main/elephant.jpg` - source image

## Setup

Requires Python 3.9 or later.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install jupyter
```

## Run

Start Jupyter from the repository root:

```bash
jupyter notebook
```

Open `Elephant-Detection-main/Elephant_Detection.ipynb` and run the cells from
top to bottom.

The notebook loads the image from the repository root, so no external download
or Colab upload is required.
