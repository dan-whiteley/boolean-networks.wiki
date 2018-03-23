see paper in [[References|References]]

### Background

Gradients of proteins effect the path of developing thalamo-cortical neurons, changes in these gradients have been found to effect relative sizes of cortical areas.

The paper focuses on 5 genes thought to be most responsible.

The gradients are simplified into 2 domain (ant/post) binary systems. eg 1 in anterior, 0 in posterior

The desired steady states are known, as is the initial state. A subset of possible networks is chosen based on likelihood, this subset contains 2^24 networks. Each of these is fed into the model.

### Model Assumptions

* Only genes involved are FGF8, Emx2, Sp8, Pax6, Coup-tfi

* Initial state: only FGF8 and only at anterior pole

* Half of the possible protein to gene interactions are removed, assuming a desired positive gradient will not inhibit another desired positive, and will not excite a desired negative. This is crucial as modelling 2^48 would be impossible but 2^24 is ok.

* _Nodes are updated asynchronously_. Authors wanted to use Markov Chain formalism. This seems highly unrealistic and problematic. Say Protein A effects both Gene B and Gene C, this assumption would say there is a 50% chance of changing state of B in that time step. The number of effected genes should not change the relationship to one particular gene. I'll change this assumption in the first remodel.

* A veto is used rather than a threshold. Meaning if 4 proteins interacted positively with a gene, and 1 negatively, the gene would be switched off (the NOT is a veto). **Not sure how the biology works on this so something to look into.**

* mRNA degrades after one time step. If the gene turns off, the related protein state will be 0 next time step.

* Genes switch off after one time step, they need permanent regulation by the proteins. **Again, need to look into the biology.**

* The absence of an inhibitor (0), will turn on gene (NOT 0). **Seems unlikely.**

Given all these unlikely assumptions it seems the result shouldn't be too reliable, but it could still give direction for which reaction-diffusion models to try out.

### Results

The 'hypothesised' network (currently accepted by aggregating several papers), failed.

The 2 best alternative networks were given in the paper. 0.1% of networks (17,000) gave more than 50% chance of reaching the desired state.

Interactions are judged by how often they appear in successful networks, eg, F inhibits E turned up 80% of the time.


