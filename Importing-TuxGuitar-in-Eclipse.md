
Importing TuxGuitar in Eclipse
A good starting point is akdmia's video, from which you can gather some information - although somewhat outdated:
http://www.tuxguitar.com.ar/downloads/tuxguitar-eclipse.ogv
The following is a brief roundup of everything that needs to be done in order to get the latest code and start the program from eclipse.
These instructions apply to the original code downloaded from sourceforge ... but should also work with this fork.
Go to the SVN Repository perspective.
Add the tuxguitar repository, at the time of writing https://svn.code.sf.net/p/tuxguitar/code
Checkout trunk, with only the files in the toplevel directory... only file children. This contains the master pom, choose an accurate name of your choice for the project on your machine.
Checkout TuxGuitar, TuxGuitar-editor-utils, TuxGuitar-gm-utils, TuxGuitar-gtp, TuxGuitar-lib, TuxGuitar-ui-toolkit, TuxGuitar-ui-toolkit-swt - fully recursive.
Make sure for all projects, that they are configured as maven projects.
In the the build path of all projects, make sure nothing is excluded. Check this on the tab "Source" of the build path preferences.
Add the projects TuxGuitar-editor-utils, TuxGuitar-gm-utils, TuxGuitar-gtp, TuxGuitar-lib, TuxGuitar-ui-toolkit, TuxGuitar-ui-toolkit-swt to the classpath of the project TuxGuitar.
Create a run configuration for the TGMainSingleton that is contained in the TuxGuitar project, and on the tab "Dependencies" add the bin folder in the TuxGuitar project to the classpath.
Run a maven install on the master pom you first checked out.
Build all other TuxGuitar projects.
Run the main class.
Congratulations, you now have a minimal running configuration you can run and debug inside eclipse. 