# Usage Instructions
Our design includes three parts, which are Tensorboard frontend (frontend), middle layer server (server), and MMS backend (Model Management System backend). You are free to run each part in different positions, as long as the machines that running frontend and server are in the same Local Area Network. This user guide will show how to run it locally. For the frontend part, due to the technical issues of the original implementation of Tensorboard, we now only support it to be run on Linux or macOS operating system.

![Tool Design](https://github.com/xianglinyang/DeepVisualInsight/blob/main/doc/design.jpg)

## Visualization Front
```diff
- Lin Yun: leave a source code scope
```
## MMS
```python
# init
mms = MMS(content_path, model_structure, epoch_start, epoch_end, period, repr_num, class_num, classes, low_dims=2,
                 cmap="tab10", resolution=100, neurons=None, temporal=False, transfer_learning=True, batch_size=1000,
                 verbose=1, split=-1, advance_border_gen=False, attack_device="cpu")
# get the encoder for the i-th epoch
encoder = mms.get_proj_model(epoch_id)
# get the decoder for the i-th epoch
decoder = mms.get_inv_model(epoch_id)

# batch project data to low dim space
'''
batch project data to 2D space
    :param data: numpy.ndarray
    :param epoch_id:
    :return: embedding numpy.ndarray
'''
embedding = batch_project(data, epoch_id)

```
### query parser
```diff
- Lin Yun: leave a source code scope
```
## Visualization Model Trainer
```python
# generate border points and get the high dimensional embeddings of all data
mms.data_preprocessing()
# train visualization model and save them in the predefine directory
mms.visualization_for_all()
```
## Data Directory
```
data(input path)
│   index.json(optional, for nosiy model)
│   new_labels.json(optional, for nosiy model) 
│   old_labels.json(optional, for nosiy model)
|
└───Model
│   │   model.py
│   │
│   └───Epoch_1
│       │   index.json
│       │   subject_model.pth
|       |   (train_data.npy)
|       |   (test_data.npy)
|       |   (border_centers.npy)
|       |   (encoder)
|       |   (decoder)
│   └───Epoch_2
|       |   ...
│   
└───Training_data
|   │   training_dataset_data.pth
|   │   training_dataset_label.pth
│   
└───Testing_data
    │   testing_dataset_data.pth
    │   testing_dataset_label.pth
```

## Environment requirement
### Frontend
Bazel 3.2.0 [[check here for more information]](https://docs.bazel.build/versions/master/install.html)
### Server
flask 1.1.2
### Backend
Please check [`deepvisualinsight/requirement.txt`](https://github.com/xianglinyang/DeepVisualInsight/tree/main/deepvisualinsight)

## Prepare data for visualizing
This step is optional, as we have already put demo-version files under `server/data`. 
1. run `conda activate DVI_newest`
2. run `python prepare_data.py`

```diff
- Lin Yun: please specify the following questions:
- (1) what is the format of the model？
- (2) what framework are we supporting now?
- (3) whether there is any user interface to select the required dataset?
- (4) Is there any parameters for prepare_data.py? how can we know which dataset to prepare?
- Zhenfeng: will change the format of prepare_data.py to support a more general input case
```

## Check your local IP address
On the machine you would like to launch the server, please check your local IP address. You may refer to [here](https://www.avg.com/en/signal/find-ip-address) for help. Then, please change the IP address in these two lines to your own local IP address:
```diff
- Lin Yun: the IP address need to be put into a configuration file, but hardcoded in a python file. In addition, the default address can be 127.0.0.1. Thus, we can assume that the client and the server are on the same machine.
- Zhenfeng: I find out that as we currently run Frontend and Backend on the same location, we may directly use localhost instead of a specific IP address, will test it later
```
1. `server/server.py` [line 59](https://github.com/xianglinyang/DeepVisualInsight/blob/main/server/server.py), original line: `app.run(host="192.168.10.115")`

2. `tensorboard/tensorboard/plugins/projector/vz_projector/data.ts` [line 423](https://github.com/xianglinyang/DeepVisualInsight/blob/main/tensorboard/tensorboard/plugins/projector/vz_projector/data.ts), original line:  `await fetch("http://192.168.10.115:5000/animation", {`

## Launch the server
On Windows OS, you may need to close the firewall.
1. run `conda activate DVI_newest`
2. run `cd server`
3. run `python server.py`<br />
To check if your server works normally, you may use another machine(e.g your phone) that connects to the same Local Area Network, then try to open `http://xxx.xxx.xxx.xxx:5000/` where `xxx.xxx.xxx.xxx` is your local IP address. If successful, you can see a message `Index Page`

## Launch the frontend
1. run `cd tensorboard`
2. run `bazel run tensorboard/plugins/projector/vz_projector:standalone`. You may take several minutes for the first time.
3. Open `http://localhost:6006/standalone.html?config=https://gist.githubusercontent.com/hzf1174/3a7e85af7d09ebdfafac3d4d3ba5e71f/raw/5bed5b244117fe2df1b82865deaf68423742cafa/config.json`.
4. May wait few seconds for computing PCA. Then switch to DVI mode.<br />
![switch DVI mode](https://raw.githubusercontent.com/xianglinyang/DeepVisualInsight/main/wiki_demo_image/switch_DVI.png)<br />
5. Input `Model Path` and `Visualization Data Path`. If you want to do online computation, please also switch the `Cache` button to yes and input `resolution`. Then click on Next button. <br />
![DVI input](https://raw.githubusercontent.com/xianglinyang/DeepVisualInsight/main/wiki_demo_image/DVI_input_entropy.png)<br />
You may need wait for few second (or few minutes if you use online computation) for server side to retreive information. At this time, you may switch the color map. <br />
![switch color map](https://raw.githubusercontent.com/xianglinyang/DeepVisualInsight/main/wiki_demo_image/switch_color_map.jpg)<br />
Now you can enjoy DeepVisualInsight :)
![DVI](https://raw.githubusercontent.com/xianglinyang/DeepVisualInsight/main/wiki_demo_image/implementation.png)<br />
## Filtering
We support keywords below. If you input multiple keywords, they are considered to be combined by an `and` operation.
* label: (support multi choice)
* prediction: (support multi choice)
* is_training: true/false
* is_correct_prediction: true/false
* new_selection: true/false
* is_noisy: true/false
* active_learning: true => (training or new selection)
* noisy_type: original/flipped/others
* original_or_flipped: true => (original or flipped noisy data)
## Hyperparameters
The following hyperparameters control the result of our tools.
| Variable               | Meaning           |
|------------------------|-------------------|
|```encoder```| Dimension Reduction network |
|```decoder```|...|


