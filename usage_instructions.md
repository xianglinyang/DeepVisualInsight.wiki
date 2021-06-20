# Usage Instructions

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
2. run `cd ~/DeepVisualInsight`
3. run `python prepare_data.py`

For `prepare_data.py`, we are now supporting following arguments:
* `--dir_path`: path to the dataset. Default value: `"/models/data/entropy/resnet18/CIFAR10"`
* `--iteration_start`: iteration starting point. Default value: `1`
* `--iteration_end`: iteration ending point. Default value: `10`
* `--iteration_period`: iteration period. Default value: `1`
* `--resolution`: resolution for background. Default value: `200`
* `--method`: training method(normal/active_learning/noisy). Default value: `active_learning`

Thus, the following line is equivalent to `python prepare_data.py`:<br />
`python prepare_data.py --dir_path /models/data/net/dataset/ --iteration_start 1 --iteration_end 10 --iteration_period 1 --resolution 200 --method active_learning`<br />
<br />
We now use the model named either `resnet18` or `ResNet18` inside the corresponding `model.py` file. It should be constructed by the Pytorch framework.  
This step cache your data under the server directory, so it can speed up your DVI when visualizing your task model. Please note that set your working dir to be `DeepVisualInsigh` when running the python script.

## Check your local IP address
On the machine you would like to launch the server, please check your local IP address. You may refer to [here](https://www.avg.com/en/signal/find-ip-address) for help. Then, please change the IP address in the file `tensorboard/tensorboard/plugins/projector/vz_projector/standalone_projector_config.json` to your own local IP address:
1. `"serverIp": "xxx.xxx.xxx.xxx"` or `"serverIp": "localhost"`. By default, `"serverIp"` is `"localhost"`

## Launch the server
On Windows OS, you may need to close the firewall.
1. run `conda activate DVI_newest`
2. run `cd ~/DeepVisualInsight`
3. run `cd server`
4. run `python server.py`<br />
To check if your server works normally, you may use another machine(e.g your phone) that connects to the same Local Area Network, then try to open `http://xxx.xxx.xxx.xxx:5000/` where `xxx.xxx.xxx.xxx` is your local IP address. If successful, you can see a message `Index Page`

## Launch the frontend
1. run `cd ~/DeepVisualInsight/tensorboard`
2. run `bazel run tensorboard/plugins/projector/vz_projector:standalone`. You may take several minutes at the first time.
3. Open `http://localhost:6006/standalone.html`.  
`http://localhost:6006/standalone.html?config=https://gist.githubusercontent.com/hzf1174/3a7e85af7d09ebdfafac3d4d3ba5e71f/raw/5bed5b244117fe2df1b82865deaf68423742cafa/config.json`. 
config is for sprite images, we should fix this in the future.
4. May wait few seconds for computing PCA. Then switch to DVI mode.<br />
![switch DVI mode](https://raw.githubusercontent.com/xianglinyang/DeepVisualInsight/main/wiki_demo_image/switch_DVI.png)<br />
5. Input `Model Path` and `Visualization Data Path`. If you want to do online computation, please also switch the `Cache` button to yes and input `resolution`. Then click on Next button. <br />
![DVI input](https://raw.githubusercontent.com/xianglinyang/DeepVisualInsight/main/wiki_demo_image/DVI_input_entropy.png)<br />
You may need to wait for a few seconds (or few minutes if you use online computation) for server side to retrieve information. At this time, you may switch the color map. <br />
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

## inspector panel
Search by metadata field
| Field | type | predicate |
|---|---|---|
| type | str | "train", "test", "unlabel" |
| new_selection | int | iteration |
| prediction | str | "T", "W" |
| label | str | label name |
| uncertainty | int | ranking |
| diversity | int | ranking |
| tot | int | ranking | 


