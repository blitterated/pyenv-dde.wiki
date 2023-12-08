# Dev Crib Sheet


### Wipe out the build cache

```sh
docker builder prune -a
```


### Build, run, and delete image with latest stable Python 3

```sh
docker builder prune -af && time \
docker build --progress=plain -t pyenv-dde .

docker run -it --rm pyenv-dde

docker rmi pyenv-dde
```


### Build, run, and delete image with latest stable Python 2

```sh
docker builder prune -af && time \
docker build --progress=plain -t pyenv-pyv2-dde --build-arg PYTHON_VERSION=2 .

docker run -it --rm pyenv-pyv2-dde

docker rmi pyenv-pyv2-dde
```


### `pyenv` init code

```sh
export PYENV_ROOT="$HOME/.pyenv"
command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"
```


### Basic `pyenv` commands

List all available versions

```sh
pyenv install -l
```

Show installed versions

```sh
pyenv versions
```


### `pyenv` commands to install and activate a Python

Install and activate latest stable Python 3

```sh
pyenv install 3
pyenv global 3
pyenv local 3
```

Install and activate latest stable Python 2

```sh
pyenv install 2
pyenv global 2
pyenv local 2
```

Install and activate specific Python 3

```sh
pyenv install 3.12.0
pyenv global 3.12.0
pyenv local 3.12.0
```

Install and activate specific Python 2

```sh
pyenv install 2.7.18
pyenv global 2.7.18
pyenv local 2.7.18
```

Upgrade pip

```sh
pip install -U pip
```

`pyenv` bash completion

```sh
source ~/.pyenv/completions/pyenv.bash
```

Initialize pyenv

```sh
source .bashrc
```


### Questions

__Q:__ Use `pyenv global 3.12.0` or `pyenv shell 3.12.0`?</br>__A:__ `global`, it's more permanent in the image instead of session only.

