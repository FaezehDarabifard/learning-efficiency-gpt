# Learning efficiency of a small GPT

This is the code from my bachelor's thesis in Computer Science at the University of Messina (2026).

The thesis is based on the paper *Benchmarking Learning Efficiency in Deep Reservoir Computing* (Cisneros, Sivic and Mikolov, CoLLAs 2022). The paper compares how fast RNNs, LSTMs, Transformers and reservoir models learn on ten sequence tasks, and it measures learning speed with a metric called WADE. I reproduced the paper's figures from the authors' released code and data and re-ran its Transformer. Then I trained a small GPT-style model and tested it on the same ten tasks. The notebooks here are for that last part.

## Notebooks

| Notebook | What it does |
| --- | --- |
| `bridge_task5.ipynb` | First run of the GPT on task 5 (basic question answering) |
| `check_task5.ipynb` | Train and test accuracy on task 5, and the questions the model gets wrong |
| `task5_experiments.ipynb` | Four setups on task 5: longer training, right padding, a bigger model. Accuracy goes from 0.81 to 0.95 |
| `all_tasks.ipynb` | The GPT on all ten tasks |
| `paper_protocol.ipynb` | The same model trained the way the paper's code does it, scored with WADE |

## Results

- The GPT solves tasks 1, 2, 3 and 5, with test accuracy of about 1.00. On the other six tasks it fits the training set, but test accuracy stays between 0.56 and 0.83.
- Under the paper's protocol the GPT first looked faster than the paper's RNN, LSTM and Transformer, but it had about 20 times more parameters. With a model of the paper's size (about 39,000 parameters) it is slower than the paper's Transformer and LSTM on nine of the ten tasks. That run is described in the thesis and is not in these notebooks.

## Requirements

Python, PyTorch, NumPy and Matplotlib. I ran the notebooks on Google Colab with a T4 GPU. The tasks come from the authors' `incremental-tasks` package. Their code is at https://github.com/hugcis/benchmark_learning_efficiency
