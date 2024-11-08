**Issue running _npm install_ using Git Bash with "distutils" not being found:**

This may be resolved by running the following command (adjust the path to Python as required):

winpty /c/Python312/python -m pip install setuptools

**Issue running _npm install_, various errors similar to: _EPERM: Operation Not Permitted_**

This issue may be resolved by closing VSCode first.