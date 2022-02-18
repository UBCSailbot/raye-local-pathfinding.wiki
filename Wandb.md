Wandb is used to log, visualize, and analyze data from sensors and our software.

## Login
Login to Wandb
```
wandb login
```
- Use `wandb login --relogin` to force relogin
- Requires creating an account and joining the [sailbot team](https://wandb.ai/sailbot)

## Usage
Set the `wandb` launch argument to true
```
roslaunch local_pathfinding <launch file> wandb:=true <other launch arguments>
```

### Changing Projects
1. Create the project on the Wandb website if it does not yet exist
2. Update the `project` argument of `wandb.init()` in [`python/wandb_log.py`](https://github.com/UBCSailbot/local-pathfinding/blob/master/python/wandb_log.py)

### Running Offline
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

## Bugs
### protobuf version incompatible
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