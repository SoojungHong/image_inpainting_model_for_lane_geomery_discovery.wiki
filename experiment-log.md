### experiment 1 : vanilla GLCIC 
training time : 2022 Oct 16 3pm ~ 2022 Oct 17 6pm 
phase 1 | train loss: 0.00742: 100%|███████████████████| 90000/90000 [16:17:01<00:00,  1.54it/s]
phase 2 | train loss: 0.00000: 100%|███████████| 10000/10000 [33:52<00:00,  4.92it/s]
phase 3 | train loss (cd): 0.00000 (cn): 0.02363: 100%|██████████████████| 40000/40000 [9:05:45<00:00,  1.22it/s]

train command :  python train.py /home/shong/mass_data/ ./result_vanilla_oct_16

python predict_all.py ./result_vanilla_oct_16/phase_3/model_cn_step40000 ./result_vanilla_oct_16/config.json /home/shong/mass_data/val/ /home/shong/mass_data/val_out_oct_16/

val_output : mass_data/val_out_oct_16
>>>>> avg correctness/completeness/quality :  0.747385290513315 0.7419986706925747 0.5958710480276501 (threshold 127)
>>>>> avg correctness/completeness/quality :  0.7629814594364949 0.7613149485805283 0.6177985518901202
 (threshold 100) 


### experiment 2 : increased architecture
increased dilated convolution layer (TODO - check other thorough architecture) 
the architecture : class CompletionNetwork_ModifiedDilation(nn.Module) 

phase 1 | train loss: 0.00429: 100%|█████████████████████████████| 90000/90000 [8:42:14<00:00,  2.87it/s]
phase 2 | train loss: 0.00000: 100%|██████████████████████████████| 10000/10000 [38:28<00:00,  4.33it/s]
phase 3 | train loss (cd): 0.00661 (cn): 0.00319: 100%|███████████████████████████| 90000/90000 [15:12:1

>>>>> avg correctness/completeness/quality :  0.747385290513315 0.7419986706925747 0.5958710480276501 (threshold 127)
>>>>> avg correctness/completeness/quality :  0.7625855778321289 0.7617870481820254 0.6179695555048109 (threshold 100)