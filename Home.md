Welcome to the TrafficProject wiki!

**Installing a C++ compiler (Cigwin or MinGW):**

1. Download the installer at https://cygwin.com/install.html
   * (Alternative, MinGW at http://www.mingw.org/category/wiki/download works)
2. Run the installer and when picking packages make sure to actually select them (most are selected like Davel)
3. Add the directory where it was installed to the Path environment variable (default was c:\cygwin\bin)
4. Check correct installation on terminal with some command (e.g. "g++ --version")


Installing eclipse (if you want it as an editor):
Get “Eclipse IDE for C/C++ Developers” at: http://www.eclipse.org/downloads/
	Might have to install Java Development Kit: 
http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

	In Eclipse install the required packages:
Help => Install New Software => Under "Work with" select "Mars - http://download.eclipse.org/releases/mars" under the options
Under "Name", expand "Programming Language" => Get "C/C++ Development Tools" and any other related C/C++ package => "Next" => "Next" => "Finish".
Create a C++ project through “File” => “New” => “Project”
Compile the project to create the binaries then run the program


Setting up SUMO:
Get the downloads at:
http://www.dlr.de/ts/en/desktopdefault.aspx/tabid-9883/16931_read-41000/
Add “dir/sumo/bin” to the environment variable
Here is a tutorial for learning SUMO:
http://sumo.dlr.de/wiki/Tutorials
Download the sources package from the SUMO website.
Unzip in the contents in the eclipse directory being used.
Create a new C++ project from within eclipse using the same name as the source folder and it will create the project with all the source files.






Network Specifics -

Simply run the simulation using the SUMO GUI by opening the ‘quickstart.sumocfg’ in the network folder.

You can run and produce various types of output files (included in the zip) using command line. Some examples:

sumo –c quickstart.sumocfg --netstate-dump file.dump
	for raw vehicle location (pretty efficient  and readable representation)
sumo –c quickstart.sumocfg --emission-output file.dump
	extremely large file with emission information, not included in zip

Build command if modifying the network (not needed if only modifying the route produced by my ruby program):

netconvert –c quickstart.netccfg

You can change the range for which the simulation runs by editing the quickstart.sumocfg file lines with ‘begin value’ and ‘end value’
If lowering the end time from 3600 ticks, there are no issues.
However, if raising to simulate for longer, you have to generate a longer traffic file using the conver.rb script. Specifically, change the following line:

(0..60*60).step(1) do |start_time|

Note: if using the old traffic file the cars will simply stop being generated after 1 hour

