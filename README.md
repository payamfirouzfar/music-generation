# Music-Generation Experiments

This repository contains two notebook experiments on generating symbolic music with deep learning. I used them to explore different ways of representing musical sequences and learning patterns from MIDI data.

## Notebooks

- `MusicGeneration_GPT.ipynb` — tokenizes MIDI events and trains a GPT-2-style TensorFlow model before writing generated output back to MIDI
- `Vaemusicgenerator.ipynb` — explores music processing with `music21` and sequence generation with TensorFlow/Keras, including latent-variable and recurrent-model ideas

## Before running

Both notebooks expect external MIDI datasets and were written for a notebook environment such as Google Colab. Paths including `/content/MIDI/dataset` must be changed if you run them locally.

The dependencies vary between the notebooks and include TensorFlow, NumPy, pandas, `mido`, `music21`, librosa, Matplotlib, Seaborn, `tf_slim`, and TensorBoardX.

## Note

These are exploratory research notebooks, not a packaged music generator. Training time, memory use, and output quality depend heavily on the MIDI corpus and model settings.
