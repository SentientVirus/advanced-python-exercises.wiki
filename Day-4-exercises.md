Here I explain which files answer which exercise, and I have included the output plots as well.

- The scripts `simple_math.py` and `test_simple_math.py` contain the answers to exercise 1. The run of the test is in `py.test.results.txt`.
- The script `simple_math.py` was updated according to exercise 2, and the test documentation generated using Sphinx is in `docs/_built/html`.
- For exercise 3, I added more lines of code to customised_plotting.ipynb to plot a Koch snowflake (taken from the Matplotlib documentation), and then I modified the colors and plotted several on top of each other to create a fancier image (`koch_snowflake.png`), which you can see here (I recommend a dark background):
<p align="center">
<img src="https://github.com/SentientVirus/advanced-python-exercises/blob/main/day4_exercises/koch_snowflake.png">
</p>

- For exercise 4, I reuploaded the `.npy` files to load the data and I wrote a script (`script_opt.py`) that creates a plot of the new model on top of the data (`approximation.png`), but I think I'm still missing something, since I had to manually scale the model by dividing the data points by 10<sup>4</sup>:
<p align="center">
<img src="https://github.com/SentientVirus/advanced-python-exercises/blob/main/day4_exercises/approximation.png">
</p>
I don't fully understand this last exercise, and I don't know if this is exactly what was intended, so it would be nice to get some feedback.