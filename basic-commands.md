#  into to worker:

```
docker run --rm --gpus all -it --env-file control_host.env --shm-size="24g" --privileged wisrovi/wyoloservice_worker:v1.0.10 zsh
```


# local test

```
docker run --rm --gpus all --env-file control_host.env --shm-size="24g" --privileged -it wisrovi/wyoloservice_worker:v1.0.10 ./train_service.sh --config /path_to_dataset/config_train.yaml
```

* Replace `path_to_dataset` for the dataset path


# EDA

```
docker run --rm --gpus all --env-file control_host.env --shm-size="24g" --privileged -it wisrovi/wyoloservice_worker:v1.0.10 python eda.py --dataset "./path/to/dataset/data.yaml" --project "xxxxx" --author "xxxxxx" --content "Esto es una prueba"
```


* Replace `path_to_dataset` for the dataset path



## Note: more information in [official docker image](https://hub.docker.com/r/wisrovi/wyoloservice_worker)
