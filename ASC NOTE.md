FROM CLAUDE:
To make biology *learnable*, we need:
State: Observed effect 
Actions: Changes to system 
Dynamics: What is the simulator?
Objective: What does success measures?
Baselines: What simple method must the learned one beat?

Some ideas:
RL control of a stochastic lac operon 
- Agent chooses the inducer to steer cells towards a particular expression level 
Questions include: Partial observability, noise, robustness(policy trained under one parameter performing under another)

Then, after training, fix the policy - treat policy plus stochastic model as a [[markov chain]]. Then, check a property such as "probability the system leaves the target range within T steps is below 0.05" using statistical model checking. 

