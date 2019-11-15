### Tensorflow-NumPy Issue
```
Traceback (most recent call last):
  File "C:\Users\Joan\workspace2\Model\src\main.py", line 6, in <module>
    import lib_pct_build_network
  File "C:\Users\Joan\workspace2\Model\src\lib_pct_build_network.py", line 4, in <module>
    from lib_pct_read_network import *
  File "C:\Users\Joan\workspace2\Model\src\lib_pct_read_network.py", line 5, in <module>
    PCTr=CDLL("./LibPCTReadNetwork.so")
  File "C:\Users\Joan\Anaconda3\lib\ctypes\__init__.py", line 347, in __init__
    self._handle = _dlopen(self._name, mode)
OSError: [WinError 193] %1 is not a valid Win32 applications
```

1. `pip uninstall numpy`
1. Download the wheel: `numpy‑1.16.3+mkl‑cp37‑cp37m‑win_amd64.whl` from https://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy
1. `pip install` on the wheel in the directory that it is in