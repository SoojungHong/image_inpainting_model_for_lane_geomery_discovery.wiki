conda create -p ./envs python=3.8 pytorch=1.8 cudatoolkit=10.2 -c pytorch


https://uoa-eresearch.github.io/eresearch-cookbook/recipe/2014/11/20/conda/

data location : /home/dzzp/data


conda virtualenv : /home/dzzp/envs

### You have to activate conda before run python code 

To activate : conda activate /home/dzzp/envs


### file transfer 

scp -P 1919 dzzp@copyland.iptime.org:/home/dzzp/envs/image_inpainting_model_for_lane_geomery_discovery/result/phase_3/step80000.png .


### Predict (inference) 

python predict.py ./result/phase_3/model_cn_step90000 ./result/config.json test.png test_result.png


### Predict all files in directory 

1. first enable the code for predicting all files (disable the code for single file prediction)

python predict.py ./result_8_dilated/phase_3/model_cn_step90000 ./result_8_dilated/config.json test.png test_result.png



