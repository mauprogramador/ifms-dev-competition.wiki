Clone the repository

```bash
git clone https://github.com/mauprogramador/ifms-dev-competition.git
```

---

## Configuration

You can create a `.env` file to configure the following options:

| **Parameter**   | **Description**                                          | **Default**   |
| --------------- | -------------------------------------------------------- | ------------- |
| `DATABASE_FILE` | Sets the database file (_.db_) absolute path             | `database.db` |
| `HOST`          | Sets the host address to listen on                       | `127.0.0.1`   |
| `PORT`          | Sets the server port on which the application will run   | `8000`        |
| `RELOAD`        | Enable auto-reload on file changes for local development | `false`       |
| `WORKERS`       | Sets multiple worker processes                           | `1`           |
| `LOGGING_FILE`  | Enable saving logs to files                              | `false`       |
| `DEBUG`         | Enable the debug mode and debug logs                     | `false`       |

- The `RELOAD` and `WORKERS` options are **mutually exclusive**.

- Setting the `HOST` to `0.0.0.0` makes the application externally available.

- Set the `DATABASE_FILE` like `/home/user/project/repository/database.db`.

- Set `WORKERS`, **maximum 4**, to start **multiple server processes**.

- Database backup files will be saved inside the `/repository` directory.

> [!TIP]
> Take a look at the [`.env.example`](./.env.example) file.

---

## Run locally with Venv

You will need [Python3.12](https://www.python.org/downloads/release/python-31211/) with [Pip](https://pip.pypa.io/en/stable/installation/) and [Venv](https://docs.python.org/3/library/venv.html) installed.

```bash
# Create new Venv
make venv

# Activate Venv
source .venv/bin/activate
```

**Option 1:** Install dependencies with **Poetry**

```bash
(.venv) make poetry-install
```

**Option 2:** Install with **Pip**

```bash
(.venv) make pip-install
```

Run the App locally


```bash
(.venv) make run
```

---

## Run with Docker

You will need [Docker](https://www.docker.com/) installed.

```bash
# Run the App in Docker Container
make docker
```