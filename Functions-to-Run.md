
**`initialize_data_for_cascades`**: reads the input data

* **Inputs:**
  * `userFilename`: the path to the file containing the user input data (our input, "sandia_users.RDS")
  * `networkFilename`: the path to the file containing the network edgelist input data (our input, "sandia_edgelist.RDS")
  * `cascadeFilename`: the path to the file containing the simulation parameters input data (our input, "sandia_init_characteristics.RDS")
* Outputs: none
* Other: 
  * Requires `id_variables` list in global environment
* *Saves several data tables to global environment
  * `users`: nodes in network 
  * `edgeList`: directed network edgelist
  * `cascades_info`: simulation parameters 

**`load_functions_and_trial_info`**: loads model functions
* Inputs: none
* Outputs: none
* Other: 
  * Requires id_variables list and users, edgeList, and cascades_info data tables in global environment
* *Saves several simulation functions (simulate_cascade) and background functions (update_prob, get_weights, find_word_identity, update_edge_weights) to global environment.

*Look for <<- command in the code

**`simulate_cascade`**: runs the simulation
* Inputs:
  * `artifact`: (str) unique identifier for the artifact that diffusing (or the cascade, if you prefer)
  * `adopters`: (vector, str) vector of user ids for the initial adopters, who use the artifact at time 0
  * `num_init_adopters = 10`: (int) the number of initial adopters in the model; if adopters is longer than num_init_adopters, it’ll take the first unique num_init_adopters entries from the vector
  * `stickiness_vector=0.4`: (float) the artifact’s stickiness (parameter Sw in the paper; scaling/fudge factor in [0,1]); can pass in a single value or a vector of multiple values and the function will simulate over all of them
  * `p_decay_vector = 0.4`: (float) the rate at which agents’ attention to the artifact fades without exposure (parameter r in the paper, in [0,1]); can pass in a single value or a vector of multiple values and the function will simulate over all of them
  * `theta_vector = 100`: (int) the agent stops adopting the artifact after they’ve had this many exposures (parameter \theta in the paper, in [0,1]); can pass in a single value or a vector of multiple values and the function will simulate over all of them
  * `quantile_cutoff = 0.85`: (float) if the median initial adopter’s identity is above this threshold, then the artifact signals that dimension of identity (parameter Q in the paper, in [0,1])
  * `numIterations = 100`: (int) the initial adopters until it is adopted by other agents; the model terminates early if the initial adopters use the artifact for this many iterations without any more adopters using it
  * `numRuns = 5`: (int) number of simulations per condition you want to do
  * `precompute_weights = FALSE`: if true, the identities signaled by the artifact are given in the cascade_info data table; if false, the script will compute the identities signaled by the artifact
  * `run = 1`: (int) which row of the cascade_info data table provides parameters for this simulation (required only if is precompute_weights true)
  * `seeds = 1000`: (int) a list of random integers to initialize the simulation; should be at least numRuns long
  * `outdir = ''`: (str) the directory in which to save the output files
* Outputs: none
* Other: 
  * Requires `id_variables` list and `users`, `edgeList`, and `cascades_info` data tables and simulation functions (`simulate_cascade`, `update_prob`, `get_weights`, `find_word_identity`, `update_edge_weights`) in global environment.
* Saves three files per cascade
  * `ts-{name}.RDS`: one row per adoption, columns show user id, time, and neighbors influencing adoption 
    * We converted this to a tsv for (see Output Data section for details)
  * `exposed-{name}`: one row per agent; the same columns as the users data table plus additional rows for: first exposure/adoption, number of exposures/adoptions, and who first exposed them. 
  * `geo-{name}.RDS`: one row per Census tract, columns show exposure and adoption statistics for that tract (e.g., time of first and 25th percentile, total # adoptions/exposures, median # adoptions/exposures, # unique users who adopted/were exposed

