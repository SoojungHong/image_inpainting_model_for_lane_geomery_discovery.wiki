### experiment 1 : vanilla GLCIC 
training time : 2022 Oct 16 3pm ~ 2022 Oct 17 6pm 
phase 1 | train loss: 0.00742: 100%|███████████████████| 90000/90000 [16:17:01<00:00,  1.54it/s]
phase 2 | train loss: 0.00000: 100%|███████████| 10000/10000 [33:52<00:00,  4.92it/s]
phase 3 | train loss (cd): 0.00000 (cn): 0.02363: 100%|██████████████████| 40000/40000 [9:05:45<00:00,  1.22it/s]

train command :  python train.py /home/shong/mass_data/ ./result_vanilla_oct_16


### experiment 2 : increased architecture
increased dilated convolution layer (TODO - check other thorough architecture) 
the architecture : class CompletionNetwork_ModifiedDilation(nn.Module) 
