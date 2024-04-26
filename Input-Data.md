* `id_variables` – a list (i.e., R’s equivalent of a dict) indicating what identity variables are included in the model. 
  * Keys are the categories of identity (e.g., income level, education level) and values are the variables within each category (e.g., for income level: above poverty line, below poverty line).
* `users.RDS` – (data.table) users (nodes) in the network, one row per user, columns are:
  * **id**: (int) the user’s unique id
  * **lat**: the latitude of the user’s location (found using Compton et al. 2013)
  * **long**: the longitude of the user’s location (found using Compton et al. 2013)
  * **{id variables}**: (float) one column for each of the identity variables given in id_variables (i.e., the dict values), each is a value in [0,1] where closer to 1 means the user affiliates more strongly with that identity.
* `edgelist.RDS` – (data.table) directed network edgelist
  * **from**: (int) first user in the dyad
  * **to**: (int) second user in the dyad 
  * **weight**: (float) the tie strength between the pair of users, each is a value in [0,1] where closer to 1 means the users in the dyad share a stronger tie.
  * **dist**: the geographic distance between the two users
  * **{id variables}_norm**: (float) one column for each of the identity categories given in id_variables (i.e., the dict keys), each is a value in [0,1] where closer to 1 means the users in the dyad are more similar in that identity category.
  * **acc_{id variables}_norm**: (float) one column for each of the identity categories given in id_variables (i.e., the dict keys). This is a more advanced feature, which wasn’t included in the paper (audience accommodation); value can be set to 1.
* `init_characteristics.RDS` – gives the parameters for each simulation in R’s native data format. One row corresponds to one cascade; columns are:
  * **word**: (int) cascade unique id
  * **var**: (str) comma-separated list of the specific identities an agent would perform by adopting the innovation; e.g., if labor_unemployed is listed as one of the identities, then adopting the innovation is a way of signaling that you are unemployed (all of the identities are listed here - happy to put this into a csv if that would help)
  * **id**: (str) comma separated list of the ids of the 10 agents that seed the cascade
  * **inc**: (bool) whether one of the identities signaled pertains to the agent's income level (can be inferred from identities_signaled)
  * **edu**: (bool) whether one of the identities signaled pertains to the agent's educational attainment (can be inferred from identities_signaled)
  * **lab**: (bool) whether one of the identities signaled pertains to the agent's laborforce participation (can be inferred from identities_signaled)
  * **seed**: (int) a random integer to initialize the simulation
  * **stickiness**: (float) the innovation's stickiness (scaling/fudge factor from 0 to 1); we assigned a value in {0.1, 0.2, ..., 1} to each cascade; there should be 10 trials associated with each combination of identities signaled, each with different stickiness.
* `trials_info.tsv` – more easily human readable version of sandia_init_characteristics.RDS (not used by the code)
  * **cascade_id**: (int) cascade unique id
  * **initial_adopters**: (str) comma separated list of the ids of the 10 agents that seed the cascade
  * **identities_signaled**: (str) comma-separated list of the specific identities an agent would perform by adopting the innovation; e.g., if labor_unemployed is listed as one of the identities, then adopting the innovation is a way of signaling that you are unemployed (all of the identities are listed here - happy to put this into a csv if that would help)
    * Note: the identities signaled are determined based on the innovation's initial adopters; in our case, we actually sampled 10 adopters that would produce the desired identities so that we could vary the conditions of the cascade
  * **income_signaled**: (bool) whether one of the identities signaled pertains to the agent's income level (can be inferred from identities_signaled)
  * **education_signaled**: (bool) whether one of the identities signaled pertains to the agent's educational attainment (can be inferred from identities_signaled)
  * **laborforce_status_signaled**: (bool) whether one of the identities signaled pertains to the agent's laborforce participation (can be inferred from identities_signaled)
  * **stickiness**: (float) the innovation's stickiness (scaling/fudge factor from 0 to 1); we assigned a value in {0.1, 0.2, ..., 1} to each cascade; there should be 10 trials associated with each combination of identities signaled, each with different stickiness.
  * Example: looking up cascade #2651 (the one where I gave the simple format file), we see that it signals income/educational/and laborforce-related identities (SNAP benefits, being out of the workforce or  unemployed, Associate's degree), and was run with a low stickiness (0.1) 
* Other parameters from the model (passed in to the functions, see below)
  * **p_decay = 0.4**: (float) the rate at which agents’ attention to the artifact fades without exposure (parameter r in the paper, in [0,1])
  * **theta = 100**: (int) the agent stops adopting the artifact after they’ve had this many exposures (parameter \theta in the paper, in [0,1])
  * **quantile_cutoff = 0.85**: (float) if the median initial adopter’s identity is above this threshold, then the artifact signals that dimension of identity (parameter Q in the paper, in [0,1])

