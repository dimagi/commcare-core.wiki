## Installing CommCare

1. To install CommCare, first install JavaRosa by running through all the setup instructions described **[[here|http:*bitbucket.org/javarosa/javarosa/wiki/GettingStarted]]**, except for one small difference: instead of cloning http://bitbucket.org/javarosa/javarosa, clone https://github.com/dimagi/javarosa. The latter is slightly more in sync with the CommCare build (although note that all changes committed to [[commcare/javarosa|https://github.com/dimagi/javarosa]] do get pushed to [[javarosa/javarosa|http:*bitbucket.org/javarosa/javarosa]]).
1. Next, clone the CommCare repo in the same location in which you cloned the javarosa repository. IE: all of the root folders of each should be in this same location.
  1. (Technically they can be located in different places, but you will need to update a number of locations in local.properties files and eclipse classpaths).
1. Ensure that both the javarosa and commcare repositories are updated to the same version (either the tip, or to compatible branches like **commcare_2.0**)
1. Import all of the relevant CommCare projects into eclipse.
1. Finally, resolve all the library dependencies.

Namely, CommCare has the same dependencies as JavaRosa. When you check out the commcare repo and attempt to build org.commcare.app/build.xml, it will expect these dependencies to be in the folder commcare/application/tools. You can either copy these jars directly into commcare/application/tools, or you can **update the 'dir.tools' variable in local.properties** of the org.commcare.app to point to the javarosa/j2me/demo-app/tools directory. The reference jars include:
* j2merosa-libraries.jar
* j2meunit-javarosa.jar
* ant-contrib.jar



To get the Ant extensions working, go to Eclipse -> Windows -> Preferences -> Ant -> Global Runtime -> a dd jar, and select the location of antcontrib jar.

Similarly, you'll want to **update the 'dir.lib' variable in your local.properties** to point to javarosa/lib, or copy the jars from javarosa-lib to commcare/application/lib. 

