This is some preliminary documentation for running your own Tactic server. I haven't tried this myself so it very well might not work. But this should get you started. The directions I have here assume that what you're trying to do is to both run and access the server on your own machine.

(1) Install and start a MongoDb server.

(2) Download the zip of the Tactic repository from Github.

(3) I recommend creating and activating a python virtual environment inside the folder. I did something like this:

```virtualenv -p /usr/bin/python2.7 tactic_env```

(The -p option lets you select a the python interpreter to be used. You want 2.7.x)

After creating the virtual environment, you have to activate it:

```source tactic_venv/bin/activate```

(4) Download all of the dependencies by doing this:

```pip install -r requirements.txt```

(5) Edit the script for starting tactic. The terminal script that I use on my OSX-based computer is in the github repository as start_tactic_local.commmand. It looks like this:

```
cd /Users/bls910/PycharmProjects/tactic
source tactic_venv/bin/activate
export USE_SSL=False
export STEP_SIZE=100
export PYTHONUNBUFFERED=1
export USE_LOCAL_SERVER=True
export CHUNK_SIZE=200
export ANYONE_CAN_REGISTER=True
/Users/bls910/PycharmProjects/tactic/tactic_venv/bin/gunicorn -b 127.0.0.1:5000 --worker-class socketio.sgunicorn.GeventSocketIOWorker tactic_run:app
```
You'll have to edit the first and last lines so that they contain the correct paths for your own machine.

(6) Execute this script. If you have lived a good life to this point, then the Tactic server will start. If it starts, but gives an error message or two, count your blessings and go on to step (7).

(7) Go to a browser and enter 127.0.0.1:5000. You should see the prompt to log in. Since there aren't any user accounts, you can't log in yet. So, click the "register' button to create an account. The first thing you should do is to create an account with the username "repository" since this is essentially the admin account. If you set ANYONE_CAN_REGISTER=False then the repository user can still create new accounts, but no one else can.

(8) The one remaining problem is that the repository on your local machine isn't populated. There's no simple fix for this right now. There is a snapshot of the repository tiles inside the folder tactic_app/repository_tiles in the github repository you downloaded. You can put them into your local repository by hand, but they will be missing the metadata. This is something to think about. The right fix might be to allow a local server to still use a remote repository.

A pointer: If you're running into trouble, then you might want to look at the code inside tactic_app/__init__.py. That's where some of the relevant startup action happens.