### running cptools2 on the config file

Sometimes eddie's python installation can cause problems, you can call the `__main__.py` file directly on the config file.

```
python /path/to/cptools2/cptools2/__main__.py /path/to/config.yml
```

----

### cptools2 cannot access ImageXpress directory.

Make sure you're on a staging node, cptools2 needs to access datastore to extract metadata from the imagexpress filenames.