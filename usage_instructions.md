# Usage Instructions
Our design includes three parts, which are Tensorboard frontend(frontend), middle layer server(server) and MMS backend(backend). You are free to run each part on different positions, as long as the machines that runing frontend and server are in the same Local Area Network. This user guide will show how to run it locally. For fronend part, due to the technical issues of the original implementation of Tensorboard, we now only support it to be run on Linux or MacOS operation system.

## Environment requirement
### Frontend
Bazel 3.2.0 [[check here for more information]](https://docs.bazel.build/versions/master/install.html)
### Server
flask 1.1.2
### Backend
Please check [`deepvisualinsight/requirement.txt`](https://github.com/xianglinyang/DeepVisualInsight/tree/main/deepvisualinsight)

## Prepare data for visualize
This step is optional, as we have already put demo-version files under `server/data`. To prepare the data, please run it on Machine250. If you would like to launch the server on a PC other than Machine250, please copy the files under `server/data`.
1. run `python prepare_data.py`

## Check your local IP address
On the machine you would like to launch the server, please check your local IP address. You may refer to [here](https://www.avg.com/en/signal/find-ip-address) for help. Then, please change the IP address in these two lines to your own local IP address:
1. `server/server.py` [line 59](https://github.com/xianglinyang/DeepVisualInsight/blob/main/server/server.py), original line: `app.run(host="192.168.10.115")`
2. `tensorboard/tensorboard/plugins/projector/vz_projector/data.ts` [line 423](https://github.com/xianglinyang/DeepVisualInsight/blob/main/tensorboard/tensorboard/plugins/projector/vz_projector/data.ts), original line:  `await fetch("http://192.168.10.115:5000/animation", {`

## Launch the server
On Windows OS, you may need to close the firewall.
1. run `cd server`
2. run `python server.py`<br />
To check if your server works normally, you may use another machine(e.g your phone) that connects to the same Local Area Network, then try to visit `http://xxx.xxx.xxx.xxx:5000/` where `xxx.xxx.xxx.xxx` is your local IP address. If success, you can see a message `Index Page`

## Launch the frontend
1. run `cd tensorboard`
2. run `bazel run tensorboard/plugins/projector/vz_projector:standalone`. You may take serveral minutes in the first time.
3. Open `http://localhost:6006/index.html`. If success, you may see a page like this.
## Hyperparameters
The following hyperparameters control the result of our tools.
| Variable               | Meaning           |
|------------------------|-------------------|
|```encoder```| Dimension Reduction network |
|```decoder```|...|


