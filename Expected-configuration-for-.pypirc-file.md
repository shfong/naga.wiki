[pypi]: https://pypi.python.org/pypi

To run **make testrelease** or **make release** to deploy nbgwas_rest to [PyPI][pypi] you must have credentials set up. 

The easiest way to do this is to create a configuration file **~/.pypirc** and fill it with the following information replacing **\<XXX\>** values with correct information:

```Bash
[distutils]
index-servers=
    pypi
    testpypi

[testpypi]
repository:https://test.pypi.org/legacy/
username = <USERNAME>
password = <PASSWORD>

[pypi]
username:<USERNAME>
password:<PASSWORD>
```