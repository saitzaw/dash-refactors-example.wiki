Project setup 

# Installation 
- Strongly recommendation for GNU/Linux Machine 
- use the pyenv 
``` shell 
curl -L https://raw.githubusercontent.com/yyuu/pyenv-installer/master/bin/pyenv-installer | bash
``` 
- install python 3.8.3 by 
``` shell 
pyenv install 3.8.3 
``` 
- use the python 3.8.3 over system python 
``` shell 
pyenv global 3.8.3 
```
- use the python 3.8.3 in local 
``` shell 
pyenv local 3.8.3 
```
- create the virtual environment 
``` shell 
python -m venv /path/to/use/virtualenv/ 
```
- activate virtual environment 
``` shell 
source /path/to/use/virtualenv/bin/activate 
``` 
- use the requirements.txt 
``` shell 
pip install requirements.txt
``` 
## Remark 
* Install packages in virtual env 
* Never use system python 

 
