Welcome to the MDRS wiki!
* repeat setting y range in Refl. plot_from_load will set y range to XAS/XRD time range. this will be overwritten by memorized y range if there is one.
* FFT is not working now, to make XAS data reduction faster
* export smoothed data in progress
* global time alignment works
* LCA internally works
* I0 correction works
* can handle bad data with I0 or I1 approaches 0 (both plus and negative)
* need to implement a file checker for each process, otherwise it just crashes