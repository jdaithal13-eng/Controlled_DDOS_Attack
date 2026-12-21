# Controlled_DDOS_Attack
# SDN DDoS Detection Lab

A small SDN lab that collects flow statistics from a Mininet experiment, prepares a labeled dataset, trains a machine learning model, and makes batch or live predictions.

## Lab setup

Run the commands inside the Kali VM where the project is installed. The project directory is `~/sdn-ddos-lab`. The configured Mininet server is `10.0.0.10`, and the controller uses TCP port `5005`.

The VM should have the project’s Python environments and dependencies installed, including Mininet, Ryu, `hping3`, and the packages in `.venv-ml`. Use the project’s existing setup; do not start a separate Mininet topology because `run_experiment.sh` creates the topology itself.

## 1. Check the SYN traffic interval

`hping3` expects its interval in microseconds. In `src/traffic/syn_traffic.py`, confirm that the value passed to `hping3 --interval` is converted as follows:

```python
f"u{round(args.interval * 1_000_000)}"
```

Then dry-run the bounded SYN command. The output should show `u50000` for an interval of `0.05` seconds:

```bash
cd ~/sdn-ddos-lab
python3 src/traffic/syn_traffic.py --count 1 --interval 0.05 --dry-run
```

## 2. Collect two experiment runs

Use two terminals. Each run uses the same run ID for the controller and the experiment. Run the preflight checks before starting the controller and before running the experiment.

### Run `exp01`

**Terminal 1 — controller:**

```bash
cd ~/sdn-ddos-lab
sudo python3 scripts/preflight.py --expect free
DDOS_RUN_ID=exp01 bash scripts/start_demo.sh
```

Proceed when preflight passes and the controller starts successfully. If preflight reports a Ryu compatibility problem, resolve the issue indicated by that output before continuing.

**Terminal 2 — experiment:**

```bash
cd ~/sdn-ddos-lab
sudo python3 scripts/preflight.py --expect listening
bash scripts/run_experiment.sh --run-id exp01 --normal-count 40 --normal-interval 0.20 --syn-count 200 --syn-interval 0.05
```

Wait for the experiment to finish. A SYN phase timeout makes this run invalid for training. Do not train until a successful replacement run has been collected.

### Run `exp02`

After `exp01` completes successfully, stop its controller and start the controller for `exp02` in Terminal 1:

```bash
cd ~/sdn-ddos-lab
bash scripts/stop_demo.sh
sudo python3 scripts/preflight.py --expect free
DDOS_RUN_ID=exp02 bash scripts/start_demo.sh
```

Run the experiment in Terminal 2:

```bash
cd ~/sdn-ddos-lab
sudo python3 scripts/preflight.py --expect listening
bash scripts/run_experiment.sh --run-id exp02 --normal-count 40 --normal-interval 0.20 --syn-count 200 --syn-interval 0.05
```

If a run times out during SYN traffic, mark that run invalid and collect a successful replacement with a new, unique run ID before training.

## 3. Prepare the dataset and train

In a third terminal, prepare the dataset and inspect the run/label counts:

```bash
cd ~/sdn-ddos-lab
.venv-ml/bin/python src/ml/prepare_dataset.py
.venv-ml/bin/python -c "import pandas as pd; d=pd.read_csv('data/processed/dataset.csv'); print(d.groupby(['run_id','label']).size())"
```

Confirm the output includes both successfully completed run IDs and both labels. If either run failed or timed out, collect a successful replacement before training.

Train the model:

```bash
.venv-ml/bin/python src/ml/train_model.py
```

## 4. Make batch predictions

Predict from the collected flow statistics and write results to `data/predictions.csv`:

```bash
cd ~/sdn-ddos-lab
.venv-ml/bin/python src/ml/predict.py --input data/flow_stats.csv --output data/predictions.csv --threshold 0.60
```

## 5. Optional live prediction

Use three terminals. The controller and experiment must use the same run ID. The live predictor also uses that run ID. The experiment runner creates its own topology.

**Terminal 1 — controller:**

```bash
cd ~/sdn-ddos-lab
sudo python3 scripts/preflight.py --expect free
DDOS_RUN_ID=live01 bash scripts/start_demo.sh
```

**Terminal 3 — live predictor:**

```bash
cd ~/sdn-ddos-lab
.venv-ml/bin/python src/ml/live_predict.py --duration 60 --run-id live01
```

**Terminal 2 — experiment:**

```bash
cd ~/sdn-ddos-lab
sudo python3 scripts/preflight.py --expect listening
bash scripts/run_experiment.sh --run-id live01 --normal-count 40 --normal-interval 0.20 --syn-count 200 --syn-interval 0.05
```

## 6. Stop the controller and clean up Mininet

After the experiment or live prediction finishes:

```bash
cd ~/sdn-ddos-lab
bash scripts/stop_demo.sh
bash scripts/cleanup_mininet.sh
```
