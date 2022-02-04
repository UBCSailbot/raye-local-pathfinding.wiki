# Wandb

## Login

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