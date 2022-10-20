### experiment 1 : vanilla GLCIC 
training time : 2022 Oct 16 3pm ~ 2022 Oct 17 6pm 
phase 1 | train loss: 0.00742: 100%|███████████████████| 90000/90000 [16:17:01<00:00,  1.54it/s]
phase 2 | train loss: 0.00000: 100%|███████████| 10000/10000 [33:52<00:00,  4.92it/s]
phase 3 | train loss (cd): 0.00000 (cn): 0.02363: 100%|██████████████████| 40000/40000 [9:05:45<00:00,  1.22it/s]

train command :  python train.py /home/shong/mass_data/ ./result_vanilla_oct_16

python predict_all.py ./result_vanilla_oct_16/phase_3/model_cn_step40000 ./result_vanilla_oct_16/config.json /home/shong/mass_data/val/ /home/shong/mass_data/val_out_oct_16/

val_output : mass_data/val_out_oct_16

>>>>> avg correctness/completeness/quality :  0.7471981848946789 0.7426427330157314 0.5961279717347743


### experiment 2 : increased architecture
increased dilated convolution layer (TODO - check other thorough architecture) 
the architecture : class CompletionNetwork_ModifiedDilation(nn.Module) 

phase 1 | train loss: 0.00429: 100%|█████████████████████████████| 90000/90000 [8:42:14<00:00,  2.87it/s]
phase 2 | train loss: 0.00000: 100%|██████████████████████████████| 10000/10000 [38:28<00:00,  4.33it/s]
phase 3 | train loss (cd): 0.00661 (cn): 0.00319: 100%|███████████████████████████| 90000/90000 [15:12:1

>>>>> avg correctness/completeness/quality :  0.7469203849808811 0.7432060280280501 0.5962638256770284 (threshold 127) 

>>>>> avg correctness/completeness/quality :  0.7634524469797274 0.7626676128289733 0.6189897295794108 (threshold 100) 

### experiment 3 : increased dilated convolution layer 
Architecture : DeepCompletionNetwork
command > python train_with_dilated.py ...

loading dataset... (it may take a few minutes)
computing mean pixel value of training dataset...: 100%|████████████████| 9972/9972 [00:15<00:00, 661.52it/s]
phase 1 | train loss: 0.00260: 100%|██████████████████| 90000/90000 [15:24:01<00:00,  1.62it/s]
phase 2 | train loss: 0.00000: 100%|██████████████████████| 10000/10000 [40:25<00:00,  4.12it/s]
phase 3 | train loss (cd): 0.02000 (cn): 0.00108: 100%|█████████████████| 90000/90000 [21:53:39<00:00,  1.14it/s]
s