# Chapter 10: Recurrent and recursive nets

* Recurrent DL builds on idea from 1980s statistics: share parameters across a model. 
* Without this sharing it would not be possible to generalize from sequence lengths not seen in training, nor possible to share statistical strength across time indices 
* Similar to how conv networks share parameters, but conv is shallow, it “only” shares with input close by – with recurrent on the other hand each member of the output is a function of the previous members of the output
* Computational graphs used to visualize, often unfolded from recursive calculation specifications
* The un-unfolded graphs use a black square to indicate a time delay of one step
* Essentially any function involving recurrence can be modelled as a recurrent network
* RNN learns a single function f that produces the next state (hidden layer h) given the previous state and the external input – as opposed to a series of functions g_t for each time step
* Many RNN configuration are possible:
  * Output at every timestep, or only output at sequence end
  * Recurrent hidden to hidden, hidden to output, output to output, output to hidden
* Hidden to hidden recurrence is Turing equivalent (but none of the other three are)
* BUT hidden to hidden recurrence requires Back Propagation Through Time (BPTT) which scales O(tau), tau being the number of time steps
* BPTT is nothing more than BP unrolled through the entire computation graph
* Teacher forcing is using the true output value of time step t to guide training, can parallelize training of time steps when only output to hidden/output connections (because the true output value is known)
* Teacher forcing can sometimes be problematic at test/production time because there can be a gap between the kinds of outputs seen at training (“true”) and the outputs seen during run (predicted)
* With hidden to hidden the hidden layer state can be regarded as a memory connecting the (distant) past with the future.
* The parameter sharing is efficient in terms of model size, but makes the model harder to train.
* There is a stationary assumption that the relationship between time step t and t+1 does not depend on t’
* When sampling a new sequence from the RNN how is it decided when to stop?
  * Train with special end symbols for discrete/symbolic outputs, or
  * Train with a sigmoid unit that predicts whether to continue, or
  * Or add tau as input (and output?)
* Bookmark section 10.5
