# City sound classification

Teaching a neural network to recognise ten city sounds, such as sirens, drilling, dogs and street music, using the UrbanSound8K recordings.

Each recording becomes a picture of its pitches over time, and the network reads that from start to finish.

| Model | Accuracy while tuning | Accuracy on the final test |
|---|---|---|
| GRU, best of 50 settings | 59.3% | not tested |
| CNN + GRU | **60.5%** | 57.6% |

Random guessing would get about 10%. Both models confuse steady engine-like noises the most: idling engines were mistaken for air conditioners or jackhammers.

The CNN + GRU also memorised its training data, so more varied recordings or stronger regularisation would be the next thing to try.

## Run it

Open `environmental-sound-classification.ipynb` on Kaggle with a GPU, and add the [UrbanSound8K](https://www.kaggle.com/datasets/chrisfilo/urbansound8k) dataset.

## Made by

Adham Anas, Abdelrahman Amgad and Badr Elsayed, for a pattern recognition course at Alexandria University.
