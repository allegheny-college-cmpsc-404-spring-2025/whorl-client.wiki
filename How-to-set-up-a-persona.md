# Welcome to the `whorl-client` wiki!

## How to set up `personas`

## `whorl-server`

Get your `whorl-server` running by following the steps below

1) Activate your `whorl-server` virtual environment

2) Run the server:

- `python manage.py runserver`

## `whorl-client`

Before proceeding, ensure you have the necessary files in place:

You need to be a directory level below `whorl-client` and `whorl-server`, and set up a file that will run persona (e.g., `Example`).

```
from persona.Ego import Ego

class Example(Ego):

    def __init__(self, mode: str):
        super().__init__("Example", name = __name__)

```

Important: The `"Example"` in `super().__init__("Example", name=__name__)` must match the persona’s name.

Now, start up `whorl-client` and ensure you have activated your virtual environment before proceeding.

1) One directory below `whorl-client` and `whorl-server`, create a `persona_creator.py` file.

2)  Update `.env` File

Modify your `.env` file to the following line:

- `API_URL="http://localhost"`

3) Start `PostgreSQL` and Connect to Your Database

- `\c <database_name>` to connect `database_name` to `user`

- Once connected, exit PostgreSQL using:

- `\q`

4)  Run `persona_creator.py`

Navigate (`cd`) to the directory where `persona_creator.py` is located and execute:

- `python persona.py`

5) Add Persona Details

* Provide the required details such as:
> Name, Prompt, Associated file (if you have one, if not, press `enter`)

6) Run the Persona

In the directory where your persona file (`Example`) is located, run:

`Talk Example`

If everything is set up correctly, your persona should now be active and able to interact with you.

## Debugging

- Run the command `\dt` to see all the databases.

- Run the command `select * from persona_personathreadmodel` to check if the `persona` is being made.

