Most of the answers in this section are directly in the code. Here I explain where to find the scripts for each exercise and expand the answer to exercise 5.
- For exercise 1, `classroom.py` contains the `classroom` module, and it is used in `run_classroom_module.py`.
- The script `numpy_exercise.py` prints the answers to exercise 2.
- For exercise 3, I originally used `numpy` to optimise `matmult.py`, so the `new_matmult.py` is the same as for day 2, but I also uploaded it to this folder.
- The scripts `mpi_ranks.py` and `mpi_sum.py` contain the answers to exercise 4.
- The notebook `gpu_computing.ipynb` contains the answers to exercise 5. When I ran the notebook, Cupy always outperformed Numpy, but the difference was bigger with bigger sizes and when I used the float32 format compared to when I used the standard float format (which I assume is float64).