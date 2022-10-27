### experiment 1 : vanilla GLCIC 
training time : 2022 Oct 16 3pm ~ 2022 Oct 17 6pm 
phase 1 | train loss: 0.00742: 100%|███████████████████| 90000/90000 [16:17:01<00:00,  1.54it/s]
phase 2 | train loss: 0.00000: 100%|███████████| 10000/10000 [33:52<00:00,  4.92it/s]
phase 3 | train loss (cd): 0.00000 (cn): 0.02363: 100%|██████████████████| 40000/40000 [9:05:45<00:00,  1.22it/s]

train command :  python train.py /home/shong/mass_data/ ./result_vanilla_oct_16

python predict_all.py ./result_vanilla_oct_16/phase_3/model_cn_step40000 ./result_vanilla_oct_16/config.json /home/shong/mass_data/val/ /home/shong/mass_data/val_out_oct_16/

val_output : mass_data/val_out_oct_16

>>>>> avg correctness/completeness/quality :  0.7471981848946789 0.7426427330157314 0.5961279717347743
>>>>> avg correctness/completeness/quality :  0.7637874833300556 0.7618383835489905 0.6187004495185671



### experiment 2 : increased architecture
increased dilated convolution layer (TODO - check other thorough architecture) 
the architecture : class CompletionNetwork_ModifiedDilation(nn.Module) 

phase 1 | train loss: 0.00429: 100%|█████████████████████████████| 90000/90000 [8:42:14<00:00,  2.87it/s]
phase 2 | train loss: 0.00000: 100%|██████████████████████████████| 10000/10000 [38:28<00:00,  4.33it/s]
phase 3 | train loss (cd): 0.00661 (cn): 0.00319: 100%|███████████████████████████| 90000/90000 [15:12:1

>>>>> avg correctness/completeness/quality :  0.7469203849808811 0.7432060280280501 0.5962638256770284 (threshold 127) 

### experiment 3 : increased dilated convolution layer 
Architecture : DeepCompletionNetwork
command >  python train_with_dilatedconv.py /home/shong/mass_data/ ./result_oct_18

loading dataset... (it may take a few minutes)
computing mean pixel value of training dataset...: 100%|████████████████| 9972/9972 [00:15<00:00, 661.52it/s]
phase 1 | train loss: 0.00260: 100%|██████████████████| 90000/90000 [15:24:01<00:00,  1.62it/s]
phase 2 | train loss: 0.00000: 100%|██████████████████████| 10000/10000 [40:25<00:00,  4.12it/s]
phase 3 | train loss (cd): 0.02000 (cn): 0.00108: 100%|█████████████████| 90000/90000 [21:53:39<00:00,  1.14it/s]
s

>>>>> avg correctness/completeness/quality :  0.7468073646882268 0.7437650433337776 0.5965164887272668 (threshold 127)
>>>>> avg correctness/completeness/quality :  0.7630749306344682 0.7631226855314998 0.6189873288126886 (threshold 100) 
>>>>> avg correctness/completeness/quality :  0.7830716606737118 0.7918343898598501 0.6510083156371481 (threshold 50)


### experiment 4 : vanilla GLCIC + perceptual loss in Completion Network (in phase 1 and in phase 3) 

python train_with_various_loss.py /home/shong/mass_data/ ./result_oct_20
 strange result - no clear restoring, takes too long time.
--> set wrong parameter in the new loss function for generator 


### experiment 5 : Deep dilated network + phase 1 and phase 2 (with new loss) phase 3 keep the same 
experiment 4 with wrong argument of loss function. Fixed. 
The output image is cleaner than results of experiment before. 
phase 1 | train loss: 0.01146: 100%|████████████████| 90000/90000 [53:09:43<00:00,  2.13s/it]
phase 2 | train loss: 0.37500: 100%|████████████████| 10000/10000 [37:18<00:00,  4.47it/s]
phase 3 | train loss (cd): 0.00040 (cn): 0.00488: 100%|██████████████████| 90000/90000 [58:57:45<00:00,  2.36s/it]
s