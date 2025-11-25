### install git
sudo yum install git -y

## install uv and uvx
curl -LsSf https://astral.sh/uv/install.sh | sh

### set the virtual environment 

uv venv --python 3.12
source .venv/bin/activate

uv pip install -r requiremetns.txt

###Command to run the app
python3 -m uvicorn app:app --host 0.0.0.0 --port 8000 --reload