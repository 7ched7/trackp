# trackp

A CLI process tracking and time reporting utility. No complicated dashboards. No unnecessary overhead. Just your terminal and the information you need.

---

## Installation

Pre-built binaries are available for Linux and Windows. Go to the [Releases](https://github.com/7ched7/trackp/releases) page and download the latest build.

### Linux

```sh
tar xzf trackp-v0.1.0-linux-x86_64.tar.gz
sudo mv trackp /usr/local/bin/
```

### Windows

1. Extract the downloaded ZIP archive.
2. Move `trackp.exe` to a directory of your choice.
3. Add that directory to your system's PATH environment variable so you can run `trackp` from any terminal.

---

## Quick Start

```sh
$ trackp server start     # 1. start server
$ trackp ls               # 2. list all processes
$ trackp add chrome       # 3. start tracking process (or: trackp add 37133)
$ trackp ps               # 4. check tracked processes
$ trackp report           # 5. generate usage report
```

---

## How It Works

**trackp** uses a client-server model built on sockets.

1. **Server**: `trackp server start` command launches the socket server, which collects tracking data from all clients.
2. **Tracking**: Each `trackp add` command spawns two threads:
    - **Process thread**: Monitors the target process and writes its runtime to a log file. When the process stops or restarts, it notifies the connection thread.
    - **Connection thread**: Monitors the server connection and forwards process events to the server. If the connection drops, it signals the process thread to stop itself.

---

## Commands

### Server

| Command | Description |
|---|---|
| `trackp server start` | Start server |
| `trackp server start --fg` | Start in foreground mode |
| `trackp server status` | Show server status |
| `trackp server stop` | Stop running server |

**Example:**

```sh
$ trackp server start
$ trackp server status
SERVER: running
HOST: 127.0.0.1:8000
TRACKED PROCESSES: 0
```

### Tracking

| Command | Description |
|---|---|
| `trackp ls` | List all processes |
| `trackp add <process_name\|pid>` | Start tracking process |
| `trackp add <process_name> -n <id>` | Track with custom tracking ID |
| `trackp add <process_name> --fg` | Track in foreground mode |
| `trackp rm <id>` | Stop tracking process |
| `trackp rename <id> <new_id>` | Rename tracking ID |

**Example:**

```sh
$ trackp add chrome -n my_browser
$ trackp rename my_browser chrome_work
$ trackp rm chrome_work
```

### Status

| Command | Description |
|---|---|
| `trackp ps` | Show running tracked processes |
| `trackp ps -a` | Include stopped processes |
| `trackp ps -d` | Show detailed information |

**Example:**

```sh
$ trackp ps -ad
TRACK ID           PROCESS    PID    STARTED              RUNTIME     STATUS    CONNECTION
chrome_work        chrome     37133  2026/06/28 10:30:42  1h 25m 30s  running   127.0.0.1/59780
41d9a30368f5       vim        --     2026/06/28 11:25:05  0h 22m 08s  stopped   127.0.0.1/50938
```

### Report

| Command | Description |
|---|---|
| `trackp report` | Generate report for current day |
| `trackp report --start <date> --end <date>` | Generate report for custom date range |

**Example:**

```sh
$ trackp report --start "2026/06/21" --end "2026/06/27"
REPORT | 2026/06/21 00:00:00 - 2026/06/27 00:00:00

PROCESS       TOTAL RUN TIME    ACTIVE DAYS
chrome        36h 12m 30s       7
mongod        18h 45m 22s       5
vim           8h 30m 41s        4
```

Relative date expressions are also supported:

```sh
$ trackp report --start "5 months ago" --end "6 days ago"
```

### Configuration

| Command | Description |
|---|---|
| `trackp config set -i <ip> -p <port> -l <limit>` | Update user configuration |
| `trackp config show` | Show current configuration |

**Example:**

```sh
$ trackp config set -i 127.0.0.1 -p 8000 -l 16
$ trackp config show
HOST IP ADDRESS: 127.0.0.1
PORT: 8000
MAXIMUM PROCESS LIMIT: 16
```

### Reset

| Command | Description |
|---|---|
| `trackp reset logs` | Clear tracking logs |
| `trackp reset config` | Reset user configuration |
| `trackp reset all` | Reset tracking logs and configuration |
| `trackp reset all -y` | Full reset without confirmation |

**Example:**

```sh
$ trackp reset all -yv
Configuration has been successfully reset to default values
```

> [!WARNING]
> Reset operations permanently remove tracking history and configuration.

---

## Some Limitations

**Server dependency**: Tracking requires a running socket server to collect and manage process events.

**Connection dependency**: If the connection between the client and server is lost, the tracking process is stopped.

**Data loss risk**: Usage durations are automatically saved every 5 minutes. Abruptly terminating the program may result in data loss.

**History persistence**: Tracking history depends on local log files. Removing these files permanently removes the corresponding history.

---

## License

[MIT](LICENSE)
