# AgreementMaker Ontology Matching System

## Developing on AgreementMaker

Development on AgreementMaker should be done on your own fork of the AgreementMaker GitHub repository.  

To fork the AgreementMaker repository, browse to the [AgreementMaker repository on GitHub](https://github.com/agreementmaker/agreementmaker) and click the Fork button on the upper right.

This will create a repository on your own account that you have full control over.

### Clone your AgreementMaker fork locally

Clone the AgreementMaker forked repository on your local computer using your favorite Git client.  For the CLI client, you can do:

    git clone https://github.com/yourname/agreementmaker.git

or

    git clone git@github.com:yourname/agreementmaker.git

where `yourname` refers to your GitHub account name.  The clone URL is also available from the repository page on GitHub.

After this, you should do an initial build:

    cd agreementmaker/AgreementMaker-OSGi
    ./gradlew build

It should be successful.

[Instructions for developing with AgreementMaker in IntelliJ IDEA](IntelliJ Setup).
