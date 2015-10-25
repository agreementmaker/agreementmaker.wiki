# Batch Mode

Running multiple matching tasks at once can be automated by creating a JSON file that describes the tasks, and then running them in AgreementMaker.

There are samples of the JSON files [here](https://github.com/agreementmaker/agreementmaker/blob/master/AgreementMaker-OSGi/AgreementMaker-BatchMode/src/test/resources/json/sample.json) and [here](https://github.com/agreementmaker/agreementmaker/blob/master/AgreementMaker-OSGi/AgreementMaker-BatchMode/src/test/resources/json/twotask.json).

After creating the file with your matching tasks, you can start the AgreementMaker GUI and go to the menu `Matchers -> Batch Mode`.  Select your file from the file chooser and AgreementMaker will run those tasks.  When the tasks are done, you will get a message box that informing you the matching tasks were complete.
