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
    mvn install

It should be successful.

Below are instructions for working with AgreementMaker in an IDE.

### Eclipse (Mars Release)

#### Download Eclipse
* Download the [Eclipse IDE for Java Developers](http://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/marsr) package of Eclipse for your platform.
* Extract Eclipse somewhere on your computer and start it up.
* Select your workspace location and continue to the Workbench, linked from the Welcome page on the upper right.

#### Install the PDE

The Eclipse Plug-in Development Environment (PDE) provides tools to work with OSGi applications.  In Eclipse-speak OSGi bundles are called `plug-ins`.  We will use the Eclipse PDE tools to run our OSGi application using the Equinox implementation of the OSGi framework.  Equinox is used by Eclipse internally (Eclipse is itself an OSGi application), so it's available directly without any further downloads.

* Go to `Help -> Install New Software ...`
* For `Work with:` select `All Available Sites`.
* After Eclipse has finished downloading the indices from all the sites, type `PDE` in the search box.  You should see `Eclipse PDE Plug-in Development Resources` under the `Eclipse Plugin Development Tools` category.
* Select the checkbox by `Eclipse PDE Plug-in Development Resources`. 
* Click Next.  Click Next.  Agree to the license, and click Finish.  This will require a restart of Eclipse.

#### Import AgreementMaker-OSGi project

If you haven't done a `mvn install` in the `AgreementMaker-OSGi` directory, do so now.  Make sure it's successful.

* From the menus, select `File -> Import -> Maven -> Existing Maven Projects`.
* For the `Root Directory` select the `AgreementMaker-OSGi` directory from wherever you've locally checked out the `agreementmaker` repository.  You should see all the sub-projects of `AgreementMaker-OSGi` listed in the Projects list, and they should all be selected.
* Click Finish to import them into your Eclipse workspace.

#### Running AgreementMaker in Eclipse

To run AgreementMaker, you need to create a proper `Run Configuration`.

* Click `Run -> Run Configurations..` from the menus.
* On the left-hand side, you should see `OSGi Framework` as a possible configuration type.  If you don't, you didn't install the Eclipse PDE tools properly.
* Right click `OSGi Framework` and click new.
* On the top, in the `Name:` textbox, give your configuration a name.
* In the bundles list, uncheck the checkbox next to `Target Platform`.  This will avoid loading all the bundles that are included with Eclipse (we just need Equinox).
* In the search box above the bundles list, type `osgi`.  Check the checkboxes next to `org.eclipse.osgi` and `org.eclipse.osgi.services`.
* Switch to the `Arguments` tab, and remove `-console` from the arguments.  They should be:

    -os ${target.os} -ws ${target.ws} -arch ${target.arch} -nl ${target.nl} -consoleLog

* Finally, click `Apply`, and click `Run` to start AgreementMaker.
* Once you close AgreementMaker, you can use the same run configuration to start it again.