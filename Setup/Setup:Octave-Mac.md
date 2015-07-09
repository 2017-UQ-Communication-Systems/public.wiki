In Mac OSX one of the best ways to install software like Octave is through a package management system like _ports_. (Another similar system is called _brew_).

To install Octave 3.8 use `port install octave-devel`. (The non -devel system will install Octave 3.2, which lacks the octave forge package management system).

After Octave is installed, you need to install some basic toolboxes. These are now also included inside macports, and you can use `port install octave-communications`. This will automatically install the required dependencies as well.


Previously you needed to install packages using octave commands such those listed below. Note that the -auto will make sure the toolbox is enabled on start up.

    pkg install -forge general
    pkg install -forge control
    pkg install -forge specfun
    pkg install -forge -auto signal 

After installation test if you can run the following code:

    x = randn(1, 101);
    plot(x);

Now to test if the signal processing toolbox is installed

    x = randn(1, 101);
    [y, shifts] = xcorr(x);
    plot(shifts, y, 'r.:');