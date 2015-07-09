Download the latest version of Octave (In 2014 this is version 3.8).  The octave website has a wiki entry listed here: [http://wiki.octave.org/Octave_for_Windows](http://wiki.octave.org/Octave_for_Windows)

There seem to be two main versions, the "official ones" on sourceforge, and the MXE builds. The MXE builds are the most up to date - but they note that they are "unofficial builds".

* [MXE-Octave](http://mxeoctave.osuv.de/) get version 3.8.1
* [Official Octave Builds for Windows](sourceforge.net/projects/octave/files/Octave%20Windows%20binaries/)

After installation test if you can run the following code:

    x = randn(1, 101);
    plot(x);

(A plot should come up, which looks random).
Now to test if the signal processing toolbox is installed

    x = randn(1, 101);
    [y, shifts] = xcorr(x);
    plot(shifts, y, 'r.:');

If there is an error in the line with `xcorr` in it - it means that the "signal" package/toolbox is not installed. In this case you can try installing it with the following command:

Untested: Try installing with `pkg install -auto -forge signal`

If you would like to export images from Octave, you can use the guide: [Exporting Figures in Octave](wiki/Exporting-Figures-Octave)

### Troubleshooting

* Problems with plotting? Seems that it was caused by using the VS release instead of MingW release.

* Seems that the 'print' command has problems if there are spaces in the directory where Octave is installed. Try to avoid this where possible.

Please report your success/findings by editing this page.

### Version 3.6 installer

If you want to get the previous release (3.6), then be sure to get the MingW release - as it seems to have better plotting functionality.

* [Octave MingW](http://sourceforge.net/projects/octave/files/Octave%20Windows%20binaries/Octave%203.6.4%20for%20Windows%20MinGW%20installer/). (51 Mb) - Might need to install two files, one for the binary, the other for the extensions.
* Previously I linked to the [Octave Visual Studio](http://sourceforge.net/projects/octave/files/Octave%20Windows%20binaries/Octave%203.6.4%20for%20Windows%20Microsoft%20Visual%20Studio/) (76 Mb) release, however it seems it has problems with plotting.
