# 2021-11-22

A declined proposal to refactor `install_pkgs` and add a `validate_pkgs` function. 

Reason of rejection: "`isee` has 'nothing to do' with that". 

Asked to change readme to make that clear.


```python
import configparser
import pip

from isee.common import get_env_var, get_file_path

def get_install_requires_packages(project_dir=None):
    if not project_dir:
        project_dir = get_env_var('GITHUB_WORKSPACE')
    path = get_file_path('setup.cfg', project_dir)
    config = configparser.ConfigParser()
    config.read(path)
    return [x for x in config['options']['install_requires'].split('\n') if x]

def install_pkgs(pkgs):
    return pip.main(['install'] + pkgs)

def install_requires(project_dir=None):
    pkgs = get_install_requires_packages(project_dir)
    return install_pkgs(pkgs)

# TODO: Should be extended to contain more cases, and eventually point to 
#  a csv files that we could maintain.
dflt_pkg_and_import_names = (
    ('scikit-learn', 'sklearn'),
    ('SoundFile', 'soundfile')
)


def validate_pkgs(pkgs, pkg_and_import_names=dflt_pkg_and_import_names):
    pkg_and_import_names = dict(pkg_and_import_names)
    for pkg in pkgs:
        import_name = pkg_and_import_names.get(pkg, pkg)
        try:
            __import__(import_name)
        except ModuleNotFoundError:
            raise
    return True
```

# 2021-02-04

CA: Remove pounds in template?

TW: To VF; probably shouldn't use pounds but another more python-standard way of templating. (Is there a more language independent standard?).
See [cookiecutter](https://github.com/cookiecutter/cookiecutter). 



