# Environment Variable Management

Using [configparser](https://docs.python.org/3/library/configparser.html), the `settings.py` file imports a configuration file named `settings.ini`, located in the application's sibling folder called `environments`. Note: all variables coming from configparser are strings, remember to parse/ cast them to the appropriate data type (int, bool, list, etc).

example `settings.ini` file:
```ini
[Test Keys]
SECRET_STRING = somestring
SECRET_ARRAY = some,example,array

[Environment]
DEBUG = True
```

example `settings.py` file:
```python
import configparser

CONFIG = configparser.RawConfigParser()
CONFIG.read('../environments/settings.ini')

DEBUG = bool(CONFIG.get('Environment', 'DEBUG'))
```