##Student Information

**Name** : Asish Panda

**Email id** : asishrocks95@gmail.com


##Project
`atom` comes with pre-compiled binaries in various packages format(`.exe`, `.deb`, `.rpm`) that is used by users to install `atom`. Although feasible, this still does not work on many linux distributions. To tackle this, `atom-shell` and `libchromiumcontent`(dependencies of `atom`) should be able to build from source while installing `atom` from source. This requires us to provide source packages of `atom-shell` and `libchromiumcontent` to be hosted in different build servers. I plan to use PPA and OPENSUSE build service.

###Deliveries 
+ Source packages for `atom`, `atom-shell` and `libchromiumcontent`.
+ Scripts to build them from the source.
+ App manager like PPA and OPENSUSE used to compile them.

###Benefits
+ `atom`, `atom-shell` and `libchormiumcontent` can be built from the source which will make it run on almost all Linux distros.
+ PPA and OPENSUSE will handle the future updates of the software for the users.
+ It will make easy for developers who want to compile the source locally for custom settings.

##Detailed Explanation
Currently `atom-shell` and `atom` provide prebuilt binaries for installing. However this comes with various
shortcomings which could be summerized as: 
+ one cannot install the software with the settings they desire.
+ Binary packages does not have a standardized way of building and description of build dependencies. Certainly details about them is provided by the developers in the README file, but it varies from packages to packages, therefore there is no general way.
+ Users have to manually install the dependencies which varies across linux suits and complicating installation procedures.

This project involves creating source packages and providing scripts to build the software. To do this I plan to use PPA for Debian based systems and OPENSUSE build for Redhat, Arch, SUSE Mandriva Linux.
To create a source package for a Debian based system, we have to follow the standards provided by them.A source package includes:
+  The upstream tarball, i.e source tarball of `atom`, `atom-shell` and `libchromiumcontent`. This will remain unmodified.
+ A debian tarball, containing files, listing the changes made by the maintainer and debian directory used for creating the debian package.
+ A `.dsc` file, listing the other two files.

If everything goes fine, one can install, say, Atom using
   `sudo apt-get install Atom`

For using OPENSUSE build, every source package must have:
+ The original source tarball.
+ A `.spec` file, which describes how to build the package.

OPENSUSE build then handles the rest. It builds packages for any selected linux. This will be considerably 
easier as compared to building for Debian based systems.

##Time schedule
######27th April - 25th May(Community Bonding Period)

+ Get to know the build scripts of `libchormiumcontent`, `atom` and `atom-shell`.
+ Read Docs of `atom` and other projects, and get to know how they are structured.
+ Go through the Docs of OPENSUSE Build; get familiar with how building of packages takes place and how packages can be uploaded.
+ Get familiar with different linux source packages format and learn how they can be hosted.
+ Discuss with my mentor for any potential plan change and finialise the main way of approaching the project.

######Debian Packages
+ A standard Debian package will consist of(say `atom`):
      + atom_1.0.orig.tar.gz
      + atom_1.0.debian.tar.gz
      + atom_1.0.dsc
+ `.debian.tar.gz` will contain all the file required to build the package. It mainly consists of
      + changelog
      + compat
      + control
      + copyright
      + Rules
+ These files consist of scripts that will build the contained software. 
+ Creating the Rules file will be a challenge as it more complicated compared to others.

######26th May to 7th June(Create package of `libchromiumcontent `for Debain based system)
+ Get fully familiar with `libchromiumcontent` dependencies, code structure.
+ Create the required files for Debian source packaging.
+ Upload it into PPA repository i.e in launchpad.

######8th June to 17th June(Create package of `atom-shell` for Debian based system)
+ Same plan as above for creating `atom-shell` package.

######18th June to 26th June(Create package of `atom` for Debian based system)
+ Same plan as above. 
+ Installing `atom` from source now, should build `atom-shell` and `libchromiumcontent` from source.

For midterm evalutions I plan to submit the Debian packages of the above softwares. If everything goes well they all should be uploaded in launchpad by now.

######27th June to 4th July(Bug testing period)
+ Check for any potential bug in any of the three packages.
+ Check whether each of software could be built from source without any problems.
+ Check if `atom-shell` and `librhomiumcontent` can be built from source while building `atom`.

######OPENSUSE BUILD SERVICE
OPENSUSE build service is an automated system that builds pacakges for different types of Linux destros. I plan to use this building service to build for Redhat, Arch, Mandriva, SUSE based linux packages.
To build from source, OPENSUSE build requires:
+ A source tarball
+ A `.spec` file

`.spec` file is similar to the RULES file of Debian. It contains all the information that the server requires 
to build a package. Also, this is less complicated as compared to Debian packages as a less complex standard
is set by OPENSUSE build.
After the files are uploaded to the server OPENSUSE provides the packages for the selected Linux destros. 
Also one point to be noted is that, the quality of the build will depend on the `.spec` file. So therefore it 
should be able to handle as many conditions as possible.


######5th July to 12th July(Researching period)
+ I plan to use this time to get myself familiar with OPENSUSE build, as(at the time of writing the proposal) I have negligible knowledge about it.
+ I will also use this time to get to know about different linux ditros packages, and how they are handled.
+ This is of course a rough idea, as during the community period, I plan to research as much as I can.

######13th July to 22nd July(`libchromiumcontent` package)
+ Create the required `.spec` file for `libchromiumcontent`.
+ Host it in OPENSUSE build.

######23rd July to 30th July(`atom-shell` package)
+ Same goal as above

######31st July to 7th August(`atom`)
+ Create the required `.spec` file.
+ As its dependencies include the above two software, proper linking to these dependencies must be handled while building atom from source.

######8th August to 21st August( Final Pens down time)
+ This is a buffer time. Due to any uncertainities that may so arise during the duration of project, this time becomes necessary to adjust any problem that took longer to solve than expected.

##Why Me/Bio
I am currently a second year student in IIIT Bhubaneswar, pursuing B.tech in Electronics and Telecommunications. I have been introduced to the world of programming when I was 16 and my first language was C++. I am proficient in python language(also my favorite) which I self taught in the last two years.
I have contributed to open source softwares. Some patches:
+ [SymPy](https://github.com/sympy/sympy/pull/8799) new `Symmetric Difference` class.
+ [Printer](https://github.com/sympy/sympy/pull/8902) for the same.
+ [Unit conversion](https://github.com/astropy/astropy/pull/2637) in astropy.
+ [SunPy Integration with Astropy](https://github.com/sunpy/sunpy/pull/1030)
+ [Better error message](https://github.com/astropy/astropy/pull/2046) in astropy.

I have also worked on a [project](https://github.com/ashutoshdas96/jarvsh) with my friend to convert speech to text and vice versa for our use in RasberryPie.