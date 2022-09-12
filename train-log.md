### data and data size 

FYI :  black background 에 white road shape 으로 데이터 생성

위치는 /home/dzzp/data_split_black/train 에 22412 이미지

/home/dzzp/data_split_black/test에 1858 이미지 저장해 두었습니다.

### train for experiment of 8 dilated convolution layers 

python train_with_various_loss.py /home/dzzp/data_split_black ./result_8_dilated


### 마스크를 아주 작은 사이즈로 고정시키고, Increase the step size and 마스크의 개수를 많이 생성하라. 
20 number of masks with 20 x 20 

python train_with_various_loss.py /home/dzzp/data_split_black ./result_20_small_masks


## Mask size 5x5 and made mask color to make more visible by adding 50 to mpv 
python train_with_various_loss.py /home/dzzp/data_split_black ./result_5by5_bright_masks 



### Predict all files in directory

    first enable the code for predicting all files (disable the code for single file prediction)

    python predict.py ./result_8_dilated/phase_3/model_cn_step90000 ./result_8_dilated/config.json test.png test_result.png


### MASS image crop and resize

date : Sep 9 2022

MASS data original size 1500 x 1500

crop original image to 9 images (size of 500 x 500), then resize to 256 x 256

Therefore, original train image number is 1108 images, new train image number is 9972 images.

Test images # : original 49, crop_resized image # : 441

val images # : 14, crop_resized images # : 126  


### data 
/home/dzzp/MASS_crop_resize_data


### original GLCIC 
training start : sep 9 , training end : sep 11 (took 3 days) 
training result : ./result_vanilla_mass_sep9


### TODO 
Set the mask size with fixed size as 48,  the min size of mask 