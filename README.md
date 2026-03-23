## Project Overview

This project implements a character-level text generation model using an LSTM-based recurrent neural network. The goal is to learn the sequential patterns of a given text corpus and then generate new text that mimics the style of the original data.

The workflow includes:
- Loading and cleaning the raw text corpus.
- Creating character-level vocabulary and mapping characters to integer indices.
- Building input–output sequences (sliding window over characters) suitable for supervised learning.
- Training an LSTM model on these sequences using TensorFlow/Keras.
- Generating new text by seeding the model with a starting string and sampling the next characters step by step with a temperature parameter to control randomness.

This project demonstrates practical skills in sequence modelling, recurrent neural networks, and working with unstructured text data.



## Tech Stack

- Python, NumPy, Pandas
- TensorFlow / Keras (LSTM layers, Embedding, Dense)
- Jupyter Notebook
- Matplotlib (for training curves)

## What I Practiced

- Formulating text generation as a sequence prediction problem.
- Preparing character-level training data and handling vocab indices.
- Designing and tuning an LSTM network (number of units, dropout, batch size, epochs).
- Using temperature-based sampling to trade off between safe and creative text.


## How to Run

1. Create and activate a Python environment.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt





***

4️⃣ Expected Output  

On GitHub, your repo will show:  
- Title: `Text Generation LSTM` (or `text-generation-lstm`).  
- Short description: “Character-level LSTM model that learns from raw text and generates new text sequences, implemented in Python with TensorFlow/Keras.”  
- README sections: Overview, Tech Stack, What I Practiced, How to Run.

***

5️⃣ How to Interpret Output  

If someone opens the repo for 10 seconds, they should immediately understand:  
- It’s a **sequence modeling** project (LSTM).  
- It uses **real code + training** (not just theory).  
- You understand preprocessing, model building, and generation.

***

6️⃣ What To Do Next  

1. Create / edit `README.md` in your LSTM folder with the text above.  
2. Upload the project + README to GitHub (via web UI if git push is still an issue).  
3. Send me the repo link here; I’ll do a final micro‑edit tailored to the Comprinno application wording.
