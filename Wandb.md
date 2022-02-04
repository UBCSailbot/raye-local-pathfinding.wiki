[Wandb Homepage](https://wandb.ai/home)

# Login
Login to Wandb using Python's interactive mode in the terminal
``` console
$ python
Python 2.7.17 (default, Feb 27 2021, 15:10:58) 
[GCC 7.5.0] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> import wandb
>>> wandb.init()
wandb: (1) Create a W&B account
wandb: (2) Use an existing W&B account
wandb: (3) Don't visualize my results
wandb: Enter your choice: 2
wandb: You chose 'Use an existing W&B account'
wandb: You can find your API key in your browser here: https://wandb.ai/authorize
wandb: Paste an API key from your profile and hit enter: 
```

# Usage
Set the `wandb` launch argument to true
```
roslaunch local_pathfinding <launch file> wandb:=true <other launch arguments>
```

# Changing Projects
1. Create the project on the Wandb website if it does not yet exist
2. Update the `project` argument of `wandb.init()` in [`python/wandb_log.py`](https://github.com/UBCSailbot/local-pathfinding/blob/master/python/wandb_log.py)

# Running Offline
1. Set the `WANDB_MODE` environment variable to `offline`: 
    ```
    export WANDB_MODE=offline
    ```
    - Check the value with `printenv WANDB_MODE`
2. Sync the run
    ```
    wandb sync <path to run directory>
    ``` 
    - Run directories can be found in `~/.ros/wandb/`
    - The run directory of the latest run is pointed to by the symbolic link `latest-run`: `wandb sync ~/.ros/wandb/latest-run`

# Bugs
## protobuf version incompatible
Error traceback:
```
Traceback (most recent call last):
  File "<file using wandb>", line 2, in <module>
    import wandb
  File "/usr/local/lib/python2.7/dist-packages/wandb/__init__.py", line 40, in <module>
    from wandb import sdk_py27 as wandb_sdk
  File "/usr/local/lib/python2.7/dist-packages/wandb/sdk_py27/__init__.py", line 12, in <module>
    from .wandb_init import init  # noqa: F401
  File "/usr/local/lib/python2.7/dist-packages/wandb/sdk_py27/wandb_init.py", line 29, in <module>
    from .backend.backend import Backend
  File "/usr/local/lib/python2.7/dist-packages/wandb/sdk_py27/backend/backend.py", line 18, in <module>
    from ..interface import interface
  File "/usr/local/lib/python2.7/dist-packages/wandb/sdk_py27/interface/interface.py", line 18, in <module>
    from wandb.proto import wandb_internal_pb2 as pb
  File "/usr/local/lib/python2.7/dist-packages/wandb/proto/wandb_internal_pb2.py", line 5, in <module>
    from google.protobuf import descriptor as _descriptor
  File "/usr/local/lib/python2.7/dist-packages/google/protobuf/descriptor.py", line 113
    class DescriptorBase(metaclass=DescriptorMetaclass):
                                  ^
SyntaxError: invalid syntax
```

Solution: 
```
pip install protobuf==3.17.3
```