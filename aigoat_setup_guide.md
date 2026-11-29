# AIGoat Setup Guide

Set up **AIGoat** locally along with its dependencies (**Python 3.11**, **Node.js**, and **Ollama**) on Linux or Windows (WSL).

> **Note:** On Linux, this guide uses `pyenv` and `fnm`. On Windows (WSL), it uses the `deadsnakes` PPA and NodeSource (`20.x`).

---

## Linux Setup

### 1. Install Build Dependencies and `pyenv`

```bash
sudo apt update && sudo apt install -y \
  build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev \
  libsqlite3-dev curl libncursesw5-dev xz-utils tk-dev libxml2-dev \
  libxmlsec1-dev libffi-dev liblzma-dev git

curl https://pyenv.run | bash
```

### 2. Configure Shell Environment

Add `pyenv` to your shell configuration (`~/.zshrc`; use `~/.bashrc` if you use Bash):

```bash
cat << 'EOF' >> ~/.zshrc
export PYENV_ROOT="$HOME/.pyenv"
[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"
EOF

source ~/.zshrc
```

### 3. Clone AIGoat and Set Python 3.11 Locally

```bash
git clone https://github.com/AISecurityConsortium/AIGoat.git
cd ~/AIGoat
pyenv install 3.11
pyenv local 3.11
```

<img src='./Photos/Linux/1.python3_11_setup.PNG'>

### 4. Install Node.js (via `fnm`)

```bash
curl -o- https://fnm.vercel.app/install | bash
export PATH="$HOME/.local/share/fnm:$PATH"
eval "$(fnm env)"
fnm install --use 26
node -v
npm -v
```

<img src='./Photos/Linux/2.node_setup.PNG'>

### 5. Install Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
curl -s http://127.0.0.1:11434 && echo ""
```

<img src='./Photos/Linux/3.ollama_setup.PNG'>

### 6. Start AIGoat

Run from the `AIGoat` directory:

```bash
./scripts/start.sh
```

---

## Windows (WSL) Setup

### 1. Install WSL Prerequisites, Python 3.11, and Node.js

Inside your WSL terminal:

```bash
sudo apt update && sudo apt install -y git curl software-properties-common
sudo add-apt-repository -y ppa:deadsnakes/ppa
sudo apt update && sudo apt install -y python3.11 python3.11-venv python3.11-dev
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

### 2. Install `zstd`

```bash
sudo apt-get update && sudo apt-get install -y zstd
```

### 3. Install Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### 4. Clone and Start AIGoat

```bash
git clone https://github.com/AISecurityConsortium/AIGoat.git
cd AIGoat
./scripts/start.sh
```

<img src='./Photos/Windows/1.py_node_ollama_setup.PNG'>

### 5. Verify Startup

Check the frontend log output:

```bash
cat AIGoat/logs/frontend.log
```

Confirm you see:

```text
Local: http://localhost:3000
```

<img src='./Photos/Windows/2.GoatAI_setup.PNG'>

### 6. Open AIGoat

Visit `http://localhost:3000/` in your browser.

<img src='./Photos/Windows/3.home_page.PNG'>

### 7. Sign in and start learning

- Click the Sign In button and choose from the available user roles (ranging from regular users to admins).
- Log in with any account to start practicing. Log in with any account to start practicing.

Note: Signing in is required to access the full content
