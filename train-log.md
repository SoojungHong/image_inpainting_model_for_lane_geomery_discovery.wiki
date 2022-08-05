### data and data size 

FYI :  black background 에 white road shape 으로 데이터 생성

위치는 /home/dzzp/data_split_black/train 에 22412 이미지

/home/dzzp/data_split_black/test에 1858 이미지 저장해 두었습니다.

### train for experiment of 8 dilated convolution layers 

python train_with_various_loss.py /home/dzzp/data_split_black ./result_8_dilated
