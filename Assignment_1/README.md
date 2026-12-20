# Assignment 1 – Detecting network attacks

Nurmakhambet Yerzhan and Mukhammedali Ramazan  
CS-2403 · Deep Learning in Cybersecurity

We wanted to see if a neural network could detect attacks better than two simpler models. We used CIC-IDS2017, where each row describes one network flow. The model looks at details like how long the flow lasted and how many packets were sent. It predicts `0` for normal traffic or `1` for an attack.

## What we did

- **Part A** — We cleaned the data and split it into training, validation and test sets. We kept flows from the same file and minute together.
- **Part B** — We trained logistic regression and histogram-based gradient boosting (HGB).
- **Part C** — We trained a neural network (MLP) three times to see how much the results changed.
- **Part D** — We compared the models and looked at the attacks they missed.

## What we found

HGB worked best on our test set. It caught **99.31% of attacks** and flagged **0.18% of normal flows** by mistake.

We also tried training without DDoS examples. All three models went from catching over 99% of DDoS flows to catching about 53%. This was the biggest difference we saw. The models had a much harder time recognizing an attack they hadn't trained on.

## How to run it

You can open [Assignment_1.ipynb](Assignment_1.ipynb) to see the saved results and graphs. We explain them in [Assignment_1_Report.docx](Assignment_1_Report.docx).

To repeat the experiment from scratch, follow these steps.

1. Open the notebook in Jupyter with Python 3.10 or newer. Run the install command at the top in a new cell.
2. Download `GeneratedLabelledFlows.zip` from the [CIC-IDS2017 dataset page](https://www.unb.ca/cic/datasets/ids-2017.html).
3. Extract the eight CSV files into `data/raw/` next to the notebook.
4. Select **Restart Kernel and Run All**.
