# Boston Housing Regression – Dockerized PyTorch Project

This project demonstrates how to **train and use a regression model with PyTorch inside a Docker container** using the Boston Housing dataset.

The main goals are:
- Train a neural network to predict house prices
- Run training and inference through Docker
- Keep the environment fully reproducible

---

## Project Structure

```
boston_housing_docker/
├── Dockerfile
├── README.md
├── requirements.txt
├── data/
│   └── housing.csv
├── checkpoints/
│   ├── checkpoint.pt
│   └── README
└── src/
    ├── entrypoint.py
    ├── model.py
    ├── train.py
    └── predict.py
```

### Description of Key Files

- **Dockerfile** – Defines the Docker image and runtime environment
- **requirements.txt** – Python dependencies
- **data/housing.csv** – Boston Housing dataset (mounted at runtime)
- **src/model.py** – PyTorch regression model definition
- **src/train.py** – Training script (saves model checkpoint)
- **src/predict.py** – Inference script (loads trained model)
- **src/entrypoint.py** – Entry point used by Docker to route commands
- **checkpoints/checkpoint.pt** – Saved trained model weights (mounted at runtime)

---

## Important: Volume Mounting

Inside the Docker image, **only the `src/` folder is copied into the container**.  
The `data/` and `checkpoints/` directories must therefore be **mounted as volumes** at runtime.

This ensures:
- The training data is accessible inside the container
- Model checkpoints persist after the container exits

If these folders are not mounted, training and inference will fail.

---

## Model Overview

The model is a **simple feed-forward neural network** for regression:
- Input layer → Hidden layer → Output layer
- `tanh` activation
- Single output neuron (house price prediction)

This is intentionally kept simple for educational purposes.

---

## Requirements

You only need:
- **Docker** (no local Python or PyTorch installation required)

---

## Build the Docker Image

From the project root:

```bash
docker build -f Dockerfile -t boston-housing .
```

---

## Training the Model

```bash
docker run --rm \
  -v $(pwd)/data:/app/data \
  -v $(pwd)/checkpoints:/app/checkpoints \
  boston-housing train
```

What this does:
- Mounts the local `data/` directory inside the container
- Mounts the local `checkpoints/` directory to store trained weights
- Trains the model and saves `checkpoint.pt`

---

## Running Predictions
You can run your docker run command followed by the argument predict and then followed by the input features (comma separated).
This is an example:
```bash
docker run --rm \
  -v $(pwd)/data:/app/data \
  -v $(pwd)/checkpoints:/app/checkpoints \
  boston-housing predict 0.24522,0,9.9,0,0.544,5.782,71.7,4.0317,4,304,18.4,396.9,15.94
```

This will:
- Load the trained model from `checkpoints/`
- Access the dataset from `data/`
- Print predictions to the console

---

## Entry Point Logic

The container uses `entrypoint.py` to decide what to run:

- `train` → runs `src/train.py`
- `predict` → runs `src/predict.py`

---

## Notes

- If you delete the `checkpoints/` directory, you must retrain the model.
- All container paths are relative to `/app`.
- Volume mounting is mandatory for both training and inference.

---

## License

This project is provided for educational purposes.
