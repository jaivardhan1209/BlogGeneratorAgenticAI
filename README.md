# How to set up Blog Agent 
### Install UV using pip
  python -m pip install uv
### intialize the repo
uv init 

### create a virtual env
uv venv 
Activate with: source .venv/bin/activate

### install all library from requirement.txt
uv add -r requirements.txt

### Create the LangGraph as usual 
Define state, node, LLM and draft your workflow

### Expose this Agetic AI graph through api
use fastApi, uvicorn 

### Debug your model using LangSmith