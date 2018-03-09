To plot the spectrum of a real or complex signal, the `pwelch` function in Matlab is quite helpful. Below are a few examples of using it for different cases. Both Matlab/Octave and Python code is provided.

# Matlab/Octave

If you are using older than 2013 MATLAB, or just want to customise your spectrum plots, you can get the output of pwelch as follows:

```matlab
    fs = 2.048e6;
    [fxx, f]=pwelch(z, [],[],[], fs);
    plot(f-(mean(f)), fftshift(10*log10(fxx)))
```

Note that this spectrum is for a two sided (complex time domain) signal. In Octave or MATLAB 2013+ you can use some additional arguments to the standard pwelch function

```matlab
    pwelch(z, [], [], [], fs, 'shift', 'db'); % Octave pwelch with centred spectrum
    pwelch(z, [], [], [], fs, 'centered', 'db'); % MATLAB 2013+ pwelch with centred spectrum
```

If you are using a real signal, then you should use

```matlab
    [fxx, f]=pwelch(z, [],[],[], fs);
    plot(f, 20*log10(fxx)) % note: assuming z is a 'voltage' signal, therefore to get power need to use 20
```

# Python

```python
    fs = 2048000
    f, Pxx = signal.welch(z, fs, nperseg=1024)
    plt.plot(np.fft.fftshift(f), np.fft.fftshift(20*np.log10(Pxx)))
```

Using fftshift will make sure that you don't get a line across your graph.