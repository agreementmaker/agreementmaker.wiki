# Loading Ontologies

AgreementMaker loads both the source and target ontologies at once.

* Select `File -> Open Ontologies...`
* On the `Source Ontology` tab, check the `Load Ontology` checkbox.  This will load the schema of the ontology.
* Click the `...` button next to the `Ontology File/URL` textbox to slect your ontology file.
* Select your ontology language and syntax.  If the ontology language and syntax don't match the ontology file, AgreementMaker will fail silently.
* Repeat the above steps for the `Target Ontology` tab.
* Click `Proceed`.

You should be able to visually browse the class and property hierarchies.  If you don't see the expected nodes in the UI, this means that the ontology was not loaded properly (mismatched language or syntax).  Restart AgreementMaker and try again.
