# Probabilistic model checking with PRISM

Two small systems modelled and checked with [PRISM](https://www.prismmodelchecker.org/), a tool that proves or computes the probability that a system behaves as required.

Lab for the critical systems course ("Systèmes critiques") at CentraleSupélec, October to November 2025.

## The two systems

| System | Model | Questions checked |
|---|---|---|
| Communication protocol that retries after a failure | Discrete-time Markov chain, 4 states | Is a message always delivered in the end? With what probability within *k* steps? Without any failure? |
| Two queues in a row with limited places | Continuous-time Markov chain | How likely is it that one or both queues are full within time *T*? How many customers are waiting on average? |

## Main results

- The protocol always delivers in the end; the success rate of each attempt decides how fast.
- With arrivals much faster than service, the first queue fills up before the second.
- Smaller queues fill up sooner; larger ones take longer to reach a steady state.

Graphs and explanations are in the [report](report/probabilistic_model_checking_report.pdf).

## Open the models

Install PRISM, open a file from `models/`, then load the `.props` file with the same name. Constants such as `PSUCC`, `N1` or `lambda` are asked for when an experiment starts.
