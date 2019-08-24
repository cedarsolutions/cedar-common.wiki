# Working with the Source Code

## Creating the Projects

Once you have finished with the procedure in [[DevelopmentEnvironment]], you're ready to work with the source code.

The source code is in a [Mercurial](http://mercurial.selenic.com/) repository provided by BitBucket.  See the project home page for more information about the Mercurial repository URLs.  You only need one Eclipse project: CedarCommon.  You don't need to get anything from the dependencies or build repositories.

In the simplest case (with a command-line Mercurial client), you'll do something like this:

```
hg clone https://bitbucket.org/cedarsolutions/cedar-common CedarCommon
```

On Windows, the easiest way to do this is from TortoiseHg.  Right click and select the **Tortoise Hg > Clone ...**  context menu.  I think it works best to clone the project right into your Eclipse workspace folder on disk.

Once the project has been cloned, open a command prompt.  In the `CedarCommon` directory, execute:

```
gradle eclipse
```

This will generate the proper Eclipse configuration files.  Then, execute:

```
gradle test
```

to build the code and execute the unit tests.

Once Eclipse configuration has been generated and you're confident that everything is working, open Eclipse and use **Import... > General > Existing Projects into Workspace** to import the project into your workspace.

## Working with the Code in Eclipse

Assuming everything builds, you should be in good shape.

Inside Eclipse, the first thing you should do is run all of the unit tests.  There are two suites: `UnitTestSuite` and `ClientTestSuite`.  Normally, the right-click context menu gives you sensible choices.  You'll use **Run As ... > JUnit Test** for `UnitTestSuite` and **Run As ... > GWT JUnit Test** for `ClientTestSuite`.  Sometimes, the GWT Eclipse plugin gets confused, and you'll have to open up `ClientTestSuite` and right click on `GWTTestSuite` before you'll get the correct runner.

## Propogating CedarCommon Changes to Applications

Remember that dependent applications like SantaExchange get CedarCommon functionality via Maven, not via an Eclipse project reference.  So, if you make changes in CedarCommon that you want to show up in SantaExchange, you have to install a new version of the jar.

The typical development model I follow is to work with a locally-installed version of the jar until reaching a good release point.  Then, I formally publish to Maven.  To install the jar locally, use:

```
gradle install
```

The `install` task builds the jars and copies them into into your local Maven repository in `~/.m2`.

Once the jars exist in your local Maven repository, you need to get Santa Exchange to use them.  The first time you install a new version, you'll also have to update the SantaExchange Eclipse project files to pick up that version. Edit the SantaExchange `build.properties` to reference the new version, and then run:

```
gradle eclipse
```

Then, open and close the SantaExchange project, and Eclipse will pick the CedarCommon jars up from `~/.m2` rather than from the online Maven repository.

Thereafter, as you make changes to an existing version of the jar, there's no need to regenerate the Eclipse project files.  Just refresh the libraries that are in use.  First, run:

```
gradle refreshLibaries
```

Then, refresh your Eclipse project using **right click > Refresh** or **F5**.

The `build.xml` Ant script wraps most of the important Gradle tasks, so you can do most of what's necessary from within Eclipse rather than using a command-line prompt.  To run the Ant script from Eclipse, open the Ant view (using **Window > Show View > Ant**), and click the little + sign.  Expand `CedarCommon` and choose `build.xml`.


## Configuring the Build

Gradle gets its configuration from properties files.  Defaults are provided for all properties inside `build.properties`, but you can override properties for your local system by creating a file called `local.properties` in the root of the each project.  You'll probably only need to override the paths to tools.   You should _not_ change `build.properties` unless you intend to check in your changes and make them permanent for everyone.


## Configuring Gradle and Maven

By default, Gradle stores its cache in `~/.gradle`, and Maven stores its local repository in `~/.m2`.  If you back up your home directory or it sits on a network drive, you may not want these big cache directories written to your home directory.  Here's how to override the location.

For gradle, use an environment variable to assign your cache directory:

```
#!bash
GRADLE_USER_HOME=c:/ken/gradle-cache
```

For Maven, create a file `~/.m2/settings.xml` and specify the path to your local repository:

```
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
  <localRepository>c:/ken/maven-repo</localRepository>
</settings>
```

