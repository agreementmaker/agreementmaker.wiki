# AgreementMaker OSGi in IntelliJ IDEA

These instructions are for *nix compatible systems.  Adjust them for other systems.

For the purposes of this tutorial, we'll work in the `$HOME/am` directory.  Adjust the location of this directory according to your preferences.

```
cd $HOME
mkdir am
cd am
```

## Download the Apache Felix OSGi implementation

IntelliJ IDEA does not bundle an OSGi distribution, so we must download one.  This tutorial uses the Apache Felix implementation of OSGi.

1. [Download the Apache Felix Framework Distribution](http://felix.apache.org/downloads.cgi#framework) to `$HOME/am`
2. Extract it.  After extracting, the framework will be in a directory similar to `$HOME/am/felix-framework-5.4.0`.

## Download IntelliJ IDEA

IntelliJ IDEA Community Edition comes with OSGi support via the Osmorc plugin (installed by default)

1. [Download IntelliJ IDEA Community Edition](https://www.jetbrains.com/idea/#chooseYourEdition) to `$HOME/am`
2. Extract it.  After extracting, IntelliJ IDEA will be in a directory similar to `$HOME/am/idea-IC-145.1617.8`.

## AgreementMaker repo

* Clone the AgreementMaker Git repository from the GitHub https URL:

```
cd $HOME/am
git clone https://github.com/agreementmaker/agreementmaker.git
```

* Execute an initial project build to create the OSGi manifests:

```
cd $HOME/am/agreementmaker/AgreementMaker-OSGi
mvn package
```

## Import project into IntelliJ

* Start IntelliJ (either via the command line or from your file manager):

```
$HOME/am/idea*/bin/idea.sh &
```

* Import a new project either when prompted from the Welcome window, or by selecting Import from the File menu.
* Navigate to `$HOME/am/agreementmaker/AgreementMaker-OSGi`, select the `pom.xml` and click Ok.
* On the next screen, you have to configure your new project.  You can accept the defaults and click Ok.

Some deviation from the defaults can be made:

Check "Import Maven projects automatically."
Phase to be used for folders update: generate-resources.

* Next, the project the AgreementMaker OSGi project should be selected.  Click Next.
* Select your project JDK.  Make sure you have the latest JDK installed and select it.
* Click Next, and finally click Finish to accept the default project name.

## Configure OSGi in IntelliJ

* Goto File -> Settings.
* In the settings dialog, go to Languages & Frameworks -> OSGi Framework Instances.
* Click the "+" icon on the left hand side, and select Felix from the popup list.
* Navigate to where you extracted your Felix framework directory and select that as the framework's home directory.
* Click Ok to save the framework, and click Ok to dismiss the settings dialog.

## Create the Run configuration

* Goto Run -> Edit Configurations...
* Click the "+" icon at the top right and add a new "OSGi Bundles" configuration.
* In the list of bundles under the "Framework & Bundles" tab, click the plus button to add our bundles to the run configuration.
* Select all the modules, except for AgreementMaker-OSGi and add them.
* Select your OSGi framework as the Felix framework.
* At the top of the dialog, update your run configuration's name to be more descriptive than "Unnamed".
* Click Ok to create the run configuration.

## Run AgreementMaker-OSGi

* Click Run -> Run or the ">" icon to run AgreementMaker OSGi.
