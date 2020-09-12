### Instruction of pipenv

https://pipenv-zh.readthedocs.io/zh_CN/latest/basics.html

### How to setup pipenv
[How to setup pipenv](https://medium.com/citycoddee/python-工具箱-1-專案必備-pipenv-a517e292f6c)

**Step1** Install Python
```bash
brew install python3
```

**Step2** Install pipenv
```bash
pip3 install pipenv
```


### pipenv command

In the `ALCPT` directory, run it to activate the venv: 

```bash
pipenv shell
```

if the `Pipfile` has updated:

```bash
pipenv install
```

install new package in `Pipfile`

```bash
pipenv install < package >
```