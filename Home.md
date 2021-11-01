Welcome to the tuxguitar wiki! 

Here I am collecting info on how to build Tuxguitar on Win or Linux.

Start with cloning this repo or some other tuxguitar repo of your choice:

git clone https://github.com/pterodactylus42/tuxguitar.git

you need some additional software, at least JDK 7 or higher and Maven 3.3 or higher to be able to build tuxguitar.

on debian systems you can install dependencies with the following commandlines:

sudo apt install build-essential default-jdk maven libfluidsynth-dev libjack-jackd2-dev libasound2-dev libgtk-3-dev

cd build-scripts/tuxguitar-linux-x86_64-deb

mvn -P native-modules package

sudo dpkg -i target/tuxguitar-*.deb

then build with

cd build-scripts/tuxguitar-linux-x86_64

mvn -P native-modules package

To run the program: cd target/tuxguitar-*

./tuxguitar.sh

if you are on windows, i think you could best go with eclipse, a jdk and maven. when that is installed, you can checkout the repo of your choice with a git client e.g. git bash. then startup eclipse and open the main folder you cloned. you can then build for windows using the build scripts in the specified windows folders.

You might encounter the error "Java VM not found". Then set a new Windows environment variable to

JAVA_HOME = C:\Program Files\Java\{whateverJRE}\bin

...your location might be different, just locate where your jre lives. Have fun while restarting Windows to make this change effective!

Tuxguitar relies on old SWT libs, which can be a trap... these libs need to be added manually in most cases because maven fails ... check out the libs for the correct version at https://archive.eclipse.org/eclipse/downloads/drops4/R-4.13-201909161045/
