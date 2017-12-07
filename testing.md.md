Unit testing
============

It's monitored by [Travis](https://travis-ci.org/Guts/isogeo-api-py-minsdk) but here comes how to execute by itself.

## Setting up test environment

### Windows

Clone or download the repository, then open a PowerShell inside the repo folder:

```ps
cd .\tests\
py -3 -m pip install --upgrade setuptools
py -3 -m venv venv3_test
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
[Environment]::SetEnvironmentVariable("ISOGEO_API_DEV_ID", "Your Isogeo API APP ID", "User")
[Environment]::SetEnvironmentVariable("ISOGEO_API_DEV_SECRET", "your Isogeo API APP SECRET", "User")
.\venv3_test\Scripts\activate
# now, from inside the virtual env
pip install --upgrade -r .\requirements_test.txt
pip install https://github.com/Guts/isogeo-api-py-minsdk/archive/master.zip
```

To use with Python 2.x, switch commands to `py -2`.

### Others

//TO DO\\

## Launch tests

Inside the virtual environment and from the repository root:

```bash
python -m unittest discover
```


