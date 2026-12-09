# Coffee Cooling — AI Evolution Capstone

**Question:** Can a model that learns Newton's Law of Cooling, without measured training data, predict the temperature of takeaway coffee after a 20-minute journey home to within **0.5°C** of the mathematical answer sheet?

**Author:** Sharon Maye (20122716)  
**Module:** The Evolution of Machine Learning and AI, SETU

## The law

Newton's Law of Cooling says that the greater the difference between the coffee's temperature and its surroundings, the faster it cools.

**Cooling law:** `dT/dt = -k(T - Ta)`  
**Exact solution:** `T(t) = Ta + (T0 - Ta) * exp(-k * t)`

The model uses a starting coffee temperature of **55°C**, an ambient temperature of **20°C**, and a cooling constant of **0.03 per minute**. Its main test is at 20 minutes. The model assumes a constant surrounding temperature and cooling constant; it does not explicitly account for cup insulation, a lid, or changing car conditions.

## How to run it

1. Open a notebook from `notebooks/` in **Google Colab**.
2. Run its cells in order, from top to bottom. Keep the stated settings and random seed when reproducing the report results.
3. Review the printed results and generated graphs. The full interpretation is in the capstone report.

| Notebook | Purpose |
|---|---|
| `notebooks/capstone_step1.ipynb` | Define the cooling law and check the exact formula against a numerical solver. |
| `notebooks/capstone_step2.ipynb` | Train the physics-informed neural network (PINN) and test its predictions. |
| `notebooks/capstone_step3.ipynb` | Compare learning from the law with learning from noisy examples. |
| `notebooks/capstone_step4.ipynb` | Run the three Week 10 checks and an optional cooling-constant experiment. |
| `notebooks/capstone_step5.ipynb` | Complete the Week 11 AI headline exercise, compare the PINN with a language model and generate the final report pack. |

## Table 1 · Results

| Quantity | Value |
|---|---|
| Biggest error against the answer sheet | 0.00105 |
| Success test | passed |
| Training time | 5 s |
| Model size | 1153 numbers |
| Example-learner, 64 examples: biggest error | 0.134 |
| Outside the range: law-learner / example-learner | 0.00076 / 1.61 |
| Smallest model that passes | 13 numbers at 2 bits = 3 bytes |
| Language model (llama3.2:1b, about 1.3 GB): its 3 answers | 39.3, 30, 74.23 |
| Language model: biggest error / spread of its answers | 35 / 44.2 |
| Time per answer: language model / your model | about 15.74 s / 6.1 µs |

## Table 2 · Checks

| Check | Result |
|---|---|
| New points | 0.00105 at the checking points, 0.00105 at 1,000 new points |
| Must always be true | holds at 100.0% of 2,000 moments |
| k changed by 20% | the answer moves by 2.17; the model's own score did not warn us |

**What the law leaves out:** The model does not account for cup insulation, whether the cup has a lid, or changes in the car temperature during the journey.

## Limits

The model can reproduce its assumed scientific law accurately without measured temperature training data. That does **not** establish that the chosen cooling constant describes a real takeaway cup. A thermometer-based journey test is proposed to compare the prediction with actual coffee temperatures.

## AI use

AI assistance and the checks made on its suggestions are documented in [AI_USE_LOG.md](AI_USE_LOG.md).
