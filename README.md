# Learning efficiency of a small GPT

Code from my bachelor's thesis in Computer Science at the University of Messina (2026).

The thesis starts from *Benchmarking Learning Efficiency in Deep Reservoir Computing* (Cisneros, Sivic and Mikolov, CoLLAs 2022), which compares how fast RNNs, LSTMs, Transformers and reservoir models learn on ten sequence tasks, using a learning-speed metric called WADE. I reproduced the paper's results with the authors' code, then trained a small GPT-style model and tested it on the same benchmark.

## Notebooks

| Notebook | What it does |
| --- | --- |
| `bridge_task5.ipynb` | First run of the GPT on task 5 (basic question answering) |
| `check_task5.ipynb` | Train vs test accuracy and error analysis on task 5 |
| `task5_experiments.ipynb` | Longer training, right padding and a bigger model: accuracy 0.81 → 0.95 |
| `all_tasks.ipynb` | The GPT on all ten tasks |
| `paper_protocol.ipynb` | The same model under the paper's training protocol, scored with WADE |

## Main results

- On the simpler tasks (1, 2, 3, 5) the GPT learns the rule and answers new examples correctly; on the harder ones it learns the training examples but does not generalise. The paper's models also score low on the harder tasks.
- At first the GPT seemed to learn faster than the paper's models, but it had about 20× more parameters. At the paper's model size, the paper's ranking holds (this check is described in the thesis).

## Requirements

Python, PyTorch, NumPy, Matplotlib. The notebooks were run on Google Colab with a GPU. The benchmark tasks come from the authors' repository: https://github.com/hugcis/benchmark_learning_efficiency
