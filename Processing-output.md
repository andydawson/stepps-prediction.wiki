## How to process csv output files from Stan v2.6.2

These output files were big, and using `read_stan_csv` was taking a long time. Instead, convert file to binary, and then read it in using a script written in `C`. Note that if `Stan` is still writing to a file, copy it first.