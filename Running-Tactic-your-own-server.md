This is some preliminary documentation for running your own Tactic server. I haven't tried this myself so it very well might not work. But this should get you started.

(1) Install and startup a MongoDb server.

(2) Download the zip of the Tactic repository from Github.

(3) I recommend creating and activating a python virtual environment inside the folder. I did something like this:

```virtualenv -p /usr/bin/python2.7 tactic_env```

(The -p option lets you select a the python interpreter to be used. You want 2.7.x)

After creating the virtual environment, you have to activate it:

```source tactic_venv/bin/activate```

(4) Next, edit the script for starting tactic. The terminal script that I use on my OSX-based computer is in the github repository as start_tactic_local.commmand. It looks like this:

cd /Users/bls910/PycharmProjects/tactic
source tactic_venv/bin/activate
export USE_SSL=False
export STEP_SIZE=100
export PYTHONUNBUFFERED=1
export USE_LOCAL_SERVER=True
export CHUNK_SIZE=200
export ANYONE_CAN_REGISTER=True
/Users/bls910/PycharmProjects/tactic/tactic_venv/bin/gunicorn -b 127.0.0.1:5000 --worker-class socketio.sgunicorn.GeventSocketIOWorker tactic_run:app
