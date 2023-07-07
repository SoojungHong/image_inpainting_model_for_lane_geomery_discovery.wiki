### training command 

#### change the python version from pycharm terminal 

Reference :

https://linuxconfig.org/how-to-change-from-default-to-alternative-python-version-on-debian-linux
step :

$ ls /usr/bin/python* /usr/bin/python /usr/bin/python2 /usr/bin/python2.7 /usr/bin/python3 /usr/bin/python3.4 /usr/bin/python3.4m /usr/bin/python3m

$ python --version Python 2.7.8

alias python='/usr/bin/python3.4'

$ . ~/.bashrc


***


#### fix error : AttributeError: module 'torch.nn' has no attribute 'SiLU'

upgrade torch version by command below. Both torch and torchvision version should be latest. 

pip install --upgrade torch torchvision


***
How to import python code in other directory 

    # some_file.py
    import sys
    # caution: path[0] is reserved for script path (or '' in REPL)
    sys.path.insert(1, '/path/to/application/app/folder')

    import file

***

git clone https://github.com/mpi4py/mpi4py.git ./mpi4py.git
cd mpi4py.git
python setup.py build --mpicc=/opt/openmpi/bin/mpicc
python setup.py install

***

how to check nvidia driver status --> dkms status nvidia

***

https://edu.itp.phys.ethz.ch/hs12/programming_techniques/openmpi.pdf

***
 Problem updating ubuntu (unmet dependencies + mismatch on package) 

https://ubuntuforums.org/showthread.php?t=2388026&page=3&p=13761809#post13761809


***

train command 

python scripts/image_train.py --data_dir ./sj_dataset --image_size 64 --num_channels 128 --num_res_blocks 3 --diffusion_steps 4000 --noise_schedule linear --lr 1e-4 --batch_size 64 

--> Segmentation fault (core dumped)


***

sampling 

MODEL_FLAGS="--image_size 64 --num_channels 128 --num_res_blocks 3"
DIFFUSION_FLAGS="--diffusion_steps 4000 --noise_schedule linear"
python scripts/image_sample.py --model_path model1050000.pt --image_size 64 --num_channels 128 --num_res_blocks 3 --diffusion_steps 4000 --noise_schedule linear