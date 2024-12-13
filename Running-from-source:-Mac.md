## Overview

Mac systems have a UNIX underpinning, and are ideal for running python based programs (which SSC is)

## Installing

To automatically set up a Mac for Seestar_alp, run the following command in Terminal (or similar)

```
curl -s https://raw.githubusercontent.com/smart-underworld/seestar_alp/main/mac/setup.sh | bash
```

This will:

1. Clone the seestar_alp software from github
2. Install the python dependencies needed for the application

## Updating

### Automatically
Run:
```
cd seestar_alp
./mac/update.sh
```

### Manually
```
cd seestar_alp
git pull
pip install -r requirements.txt
```

## Running
```
cd seestar_alp
python ./root_app.py
```

Once you see the message "Startup Complete" - the web interface should be available in your browser at http://localhost:5432/