Here, the contents are very similar to the original folder, I just removed the markdown files and PDFs with the presentations.

* The answer to exercise 1 is in the folder `animals`. The folder also contains the original `mammals.py`, `birds.py` and `fish.py` scripts. The script `test_package.py` runs the `animals` package.

* The answer to exercise 2 is in the folder `buggy`. The code should work when it is run now (it still has the debugger line of code).

* In exercise 3, there are three relevant parts:
  * a. In `matmult.py`, the lines that take the most time are the matrix multiplication lines (last part of the code, which I turned into a function called `X_Y_iter`), as it can be seen in the `matmult_lprof.txt` file.
  * b. For `euler72.py`, the loop in the `factorize` function seems to be affecting performance the most, as it can be checked in the `euler72_lprof.txt` file.
  * c. The best way to optimise `matmult.py` is to use the `numpy` function `matmul` in the `X_Y_iter` function. I also optimised all the other sections of the code by using `numpy` functions. The difference in performance can be seen by comparing `matmult_lprof.txt` to the `new_matmult_lprof.txt`, where the latter is the modified version of the code.
