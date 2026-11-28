# DQN LunarLander

This project trains a Deep Q-Network (DQN) agent to solve Gymnasium's
`LunarLander-v3` environment with Stable-Baselines3. The notebook demonstrates
how to train, evaluate, save, load, and resume an agent while recording videos
and TensorBoard metrics.

## Prerequisites

- Python 3.10 or later
- Git
- A C/C++ build toolchain
- SWIG, which is required to build `box2d-py`

### Install system dependencies

**Ubuntu/Debian**

```bash
sudo apt-get update
sudo apt-get install -y build-essential python3-dev python3-venv swig git
```

**macOS with Homebrew**

```bash
brew install python swig git
```

On Windows, install Python and Git, then install SWIG with your preferred
package manager or from the [SWIG website](https://www.swig.org/download.html).

## Step 1: Create and activate a virtual environment

From the project directory, create an isolated Python environment:

```bash
python3 -m venv .venv
```

Activate it on macOS or Linux:

```bash
source .venv/bin/activate
```

Activate it on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Confirm that the environment is active:

```bash
python --version
python -m pip --version
```

## Step 2: Install the Python dependencies

Upgrade `pip`, then install the project requirements:

```bash
python -m pip install --upgrade pip
```

The requirements include JupyterLab, Box2D, Gymnasium, Stable-Baselines3, and
TensorBoard support. A separate installation cell inside the notebook is not
required.

For a CPU-only PyTorch installation on supported Linux and Windows systems,
install PyTorch before the requirements:

```bash
python -m pip install torch --index-url https://download.pytorch.org/whl/cpu
python -m pip install -r requirements.txt
```

## Run the notebook

Start JupyterLab from the project directory:

```bash
jupyter lab --ip=127.0.0.1 --port=8888 --no-browser
```

Open the URL printed in the terminal, then run
`Copy_of_saving_loading_dqn.ipynb` from top to bottom.

The server options mean:

- `--ip=127.0.0.1`: accept connections only from this computer.
- `--port=8888`: serve JupyterLab on port 8888.
- `--no-browser`: do not open a browser automatically.

Only use `--ip=0.0.0.0` when remote access is required and the network,
firewall, authentication, and access controls are configured appropriately.

## TensorBoard

The notebook starts TensorBoard automatically. To launch it separately:

```bash
tensorboard --logdir tb_logs --port 6006
```

Then open <http://127.0.0.1:6006>.

Typical metrics include episode reward, episode length, exploration rate,
training loss, learning rate, and training speed.

## Generated output

- `models/dqn_lunar/`: model checkpoints and replay buffers
- `tb_logs/`: TensorBoard event files
- `videos/progress/`: videos captured during training
- `videos/final/`: videos from final evaluation

## References

- [Gymnasium documentation](https://gymnasium.farama.org/)
- [LunarLander environment](https://gymnasium.farama.org/environments/box2d/lunar_lander/)
- [Stable-Baselines3 documentation](https://stable-baselines3.readthedocs.io/)
- [Stable-Baselines3 repository](https://github.com/DLR-RM/stable-baselines3)
- [RL Baselines3 Zoo](https://github.com/DLR-RM/rl-baselines3-zoo)
