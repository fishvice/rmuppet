# rmuppet
Interaction with the Muppet HCR system

Installing builds ADMB and muppet from source. ADMB builds in parallel, with as many jobs as
there are CPUs, up to 8: about 2.5 minutes in all, against over 10 one file at a time. To choose
the number of jobs, set `MAKEFLAGS` when installing, e.g.:

```r
Sys.setenv(MAKEFLAGS = "-j2")
remotes::install_github("fishvice/rmuppet")
```

GNU make before 4.2, such as macOS's 3.81, doesn't pass on `-j1`, so it still builds with up to 8 jobs.
