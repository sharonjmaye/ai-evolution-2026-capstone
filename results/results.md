# 20122716_Maye_Report: results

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
