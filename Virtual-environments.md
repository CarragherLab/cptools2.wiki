As running cellprofiler on eddie requires loading a python virtual environment which is unique to each user, when cptools2 automatically generates the submission scripts, it tries to insert the correct path to the virtual environment for the user that generated it.

This requires storing the `user: path/to/virtual_env` information in a `yaml` file. In the Carragher lab's case this is in `/exports/igmm/eddie/Drug-Discovery/cp_venvs.yaml`.

This is in the form of:

```yaml
s9012390: /path/to/venv/bin/activate
s0002389: /path/to/my_venv/bin/activate
```

Which can be modified if new users join the group or if a new virtual environment is created.

--------

To change where cptools2 looks for the virtual environment store, you will have to modify the `load_venv_store()` function within `cptools2/generate_scripts.py`, there is a list named `possible_paths`, which contains a list of paths which cptools2 looks for in order. 

