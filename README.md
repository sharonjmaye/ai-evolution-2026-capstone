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

## Results

The PINN passed the **20-minute, ±0.5°C** success test against the mathematical answer sheet. In the Week 9 comparison, it was more accurate than the example-learner, although the numerical solver was faster. See **Sections 4–6 of the capstone report** for figures, tables and discussion.

## Checks

| Check | Result |
|---|---|
| New points | Maximum error: **0.000802°C** at 200 checking points and **0.000806°C** at 1,000 new points. |
| Must always be true | Coffee remained at or above the 20°C ambient temperature and did not warm: **100%** of 2,000 moments. |
| 20% wrong-law test | Raising `k` by 20% changed the 20-minute prediction by **2.17°C**; training loss did not flag the incorrect parameter. |

## Limits

The model can reproduce its assumed scientific law accurately without measured temperature training data. That does **not** establish that the chosen cooling constant describes a real takeaway cup. A thermometer-based journey test is proposed to compare the prediction with actual coffee temperatures.

## AI use

AI assistance and the checks made on its suggestions are documented in [AI_USE_LOG.md](AI_USE_LOG.md).
