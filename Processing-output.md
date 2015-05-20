## How to process csv output files from Stan v2.6.2

These output files were big, and using `read_stan_csv` was taking a long time. Instead, convert file to binary using a script written in `C`, and then read it in using `R`. Note that if `Stan` is still writing to a file, copy it first.

### To proces `fname.csv`:
1. If you have `gcc` installed, in `stepps-prediction/r` type `make`.
2. Then, in `stepps-prediction/output`, run `../r/stan2bin fname`. Now you should see `fname.bin` in `stepps-prediction/output`.
3. Then ...