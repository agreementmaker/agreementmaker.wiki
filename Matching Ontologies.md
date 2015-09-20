# Matching Ontologies

To match two ontologies you must run a matching algorithm followed by a selection algorithm.
The matching algorithm creates the similarity matrix. The selection algorithm then creates the alignment given the similarity matrix and a cardinality (eg., 1 to 1, 1 to n).

* Click the `Match!` button on the `Matching Tasks Control Panel`.
* On the `Matching Algorithm` tab, select the aglorithm you want to run from the list of matching algorithms and set its parameters.
* On the `Selection Algorithm` page, you want to use the `Maximum Weighted Bi-partite Matching Selection` selection algorithm.  This algorithm currently computes a 1-1 alignment.
* Click `Run Matching Task`.

A progress window will pop up.  When the algorithm is done, the `Ok` button will become active, so that you can dismiss the progress window.  A new row for the matcher will be added to the matchers table in the `Matching Tasks Control Panel`.
