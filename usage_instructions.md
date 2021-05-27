# Usage Instructions
Our design includes three parts, which are Tensorboard frontend (frontend), middle layer server (server), and MMS backend (Model Management System backend). You are free to run each part in different positions, as long as the machines that running frontend and server are in the same Local Area Network. This user guide will show how to run it locally. For the frontend part, due to the technical issues of the original implementation of Tensorboard, we now only support it to be run on Linux or macOS operating system.

![Tool Design](https://github.com/xianglinyang/DeepVisualInsight/blob/main/doc/design.jpg)

## query parser
```typescript
fetch("http://"+ip_address+":5000/animation", {
        method: 'POST',
        body: JSON.stringify({"cache": this.DVIUseCache, "path": this.DVIsubjectModelPath,  "iteration":iteration,
              "resolution":this.DVIResolution, "data_path": this.DVIsubjectModelPath + '/data'}),
        headers: headers,
        mode: 'cors'
      })
```
## MMS
```python
# init
mms = MMS(content_path, model_structure, epoch_start, epoch_end, period, repr_num, class_num, classes, low_dims=2,
                 cmap="tab10", resolution=100, neurons=None, temporal=False, transfer_learning=True, batch_size=1000,
                 verbose=1, split=-1, advance_border_gen=False, attack_device="cpu")
################### Trainer #####################
################### Backend API #####################
################### Evaluation Functions #####################
################### Visualization #####################
################### Case Studies Related #####################

```
### Visualization Model Trainer
```python
mms.data_preprocessing()
mms.visualization_for_all()
```
### Backend APIs
```python
'''get autoencoder model'''
encoder = mms.get_proj_model(epoch_id)
decoder = mms.get_inv_model(epoch_id)


'''Dimension reduction'''
embedding = mms.batch_project(data, epoch_id)
embedding = mms.individual_project(data, epoch_id)
recon = mms.batch_inverse(data, epoch_id)
recon = mms.individual_inverse(data, epoch_id)

'''tool'''
result = mms.get_incorrect_predictions(epoch_id, data, targets)

repr_data = mms.get_representation_data(epoch_id, data)
repr_data = mms.get_epoch_train_repr_data(epoch_id)
repr_data = mms.get_epoch_test_repr_data(epoch_id)
labels = mms.get_epoch_train_labels(epoch_id)
labels = mms.get_epoch_test_labels(epoch_id)

pred = mms.get_pred(epoch_id, data)
pred = mms.get_epoch_train_pred(epoch_id)
pred = mms.get_epoch_test_pred(epoch_id)

embedding = mms.batch_embedding(data, epoch_id)
border_repr = mms.get_epoch_border_centers(epoch_id)
```
### Evaluation Functions
```python
'''project'''
# nn preserving property
val = mms.proj_nn_perseverance_knn_train(epoch_id, n_neighbors=15)
val = mms.proj_nn_perseverance_knn_test(epoch_id, n_neighbors=15)

# boundary preserving property
val = mms.proj_boundary_perseverance_knn_train(epoch_id, n_neighbors=15)
val = mms.proj_boundary_perseverance_knn_test(epoch_id, n_neighbors=15)

# temporal preserving property
val = mms.proj_temporal_perseverance_train(n_neighbors=15)
val = mms.proj_temporal_perseverance_test(n_neighbors=15)

'''inverse'''
# prediction accuracy
val = mms.inv_accu_train(epoch_id)
val = mms.inv_accu_test(epoch_id)

# confidence difference
val = mms.inv_conf_diff_train(epoch_id)
val = mms.inv_conf_diff_test(epoch_id)

# mse
val = mms.inv_dist_train(epoch_id)
val = mms.inv_dist_test(epoch_id)

# single instance
pred, conf_diff = point_inv_preserve(epoch_id, data)

'''subject model'''
accu = mms.training_accu(epoch_id)
accu = mms.testing_accu(epoch_id)
```
### Case Studies Related
```python
'''active learning'''
idxs = mms.get_new_index(epoch_id)
idxs = mms.get_epoch_index(epoch_id)

'''noise data(mislabelled)'''
idxs = mms.noisy_data_index()
labels = mms.get_original_labels()
```
### Viualization 
```python
'''background'''
grid, decision_view = mms.get_epoch_decision_view(epoch_id, resolution=-1)
color = mms.get_standard_classes_color()

'''generate diagram'''
x_min, y_min, x_max, y_max = mms.get_epoch_plot_measures(epoch_id)

# general setting
mms._init_plot(is_for_frontend=False)
mms.show(epoch_id)
mms.savefig(epoch_id, path)

# customized
mms._customized_init()
mms.customize_visualize(epoch_id, train_data, train_labels, test_data, test_labels, path, highlight_index)

# active learning specific
mms._al_visualize_init()
mms.al_visualize(epoch_id, train_data, train_labels, path, highlight_index)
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
│   │   testing_dataset_data.pth
│   │   testing_dataset_label.pth
│
└───data
|   │   training_dataset_data.pth
|   │   training_dataset_label.pth
|   │   testing_dataset_data.pth
|   │   testing_dataset_label.pth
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
2. run `cd ~/DeepVisualInsight`
3. run `python prepare_data.py`

For `prepare_data.py`, we are now supporting following arguments:
* `--dir_path`: path to the dataset. Default value: `"/models/data/"`
* `--dir_name`: dataset name. Default value: `"entropy"`
* `--iteration_start`: iteration starting point. Default value: `1`
* `--iteration_end`: iteration ending point. Default value: `10`
* `--iteration_period`: iteration period. Default value: `1`
* `--resolution`: resolution for background. Default value: `200`
* `--method`: training method(normal/active_learning/noisy). Default value: `active_learning`

Thus, the following line is equivalent to `python prepare_data.py`:<br />
`python prepare_data.py --dir_path /models/data/ --dir_name entropy --iteration_start 1 --iteration_end 10 --iteration_period 1 --resolution 200 --method active_learning`<br />
<br />
We now use the model named either `resnet18` or `ResNet18` inside the corresponding `model.py` file. It should be constructed by the Pytorch framework.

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


