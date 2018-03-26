Welcome to the WARPlab_IF wiki!

This project contains all the necessary files to run the WARPlab scrip to run an experiment and save data for an integer-forcing linear receiver. 

**Important:** Before proceding with tryin the code shared in this GitHub project you need to make sure that the example provided by MANGO: `wl_example_mimo_ofdm_txrx.m` works with your computer, WARP boards and so on. For more details on how to make sure things really work please check the WARP and WARPlab wiki start page: [https://warpproject.org/trac/wiki/WikiStart](https://warpproject.org/trac/wiki/WikiStart), where you can also find the example .m file of the MIMO OFDM network.

**Important:** the LDPC encoder and decoder .m files could not be shared since these files were not created by me and I am not at liberty to share this code. Please make sure that before you run this code on your own machine you have a compatible encoder and decoder file that have these inputs and outputs, or you just comment the coded part of the transmitter and receiver files.

The most basic file that I created and which you can test everything is working properly for the IF linear receiver experiment is `w_lin_rec_mimo_ofdm_txrx_dithers_08_05_repEXP_noAGC.m` . 
If this .m scrip  runs correctly with no errors, then you are set to run your own longer experiments. 


The way the framework was build is in two steps: 
1. **TRANSMITTER**: Run the file: `w_v9multiple_exp_BU_4and9QAM.m` which sets some general parameters for the experiment and the number of frames to be sent that will be saved in one workspace. The total number of workspaces generated is set by the values of the TX RF and BB gains through the variables: `tx_BB_gains_vec`, `tx_RF_gains_vec`. This file calls the actual transmitter .m file: `w_v9repeat_EXP_BU_4and9QAM.m`. In this file, the OFDM frame structure is created and random data is generated with the corresponding OFDM training pilots and subcarriers. This transmitter uses the same frame structure as the one described on the WARP wiki page. 
Once this script starts, make sure you have plenty of space on your own drive to save the workspaces. A 50 frame workspace with 500 OFDM data symbols per frame takes about 220 MB.

2. **RECEIVER**: Once you have run your experiment and saved the raw time samples and other information in the workspaces, you run the decoder: `dec_NewCodes_NullSymb_F2F3_D.m`. This file includes all the implemented receivers: 
* Maximum likelihood
* zero-forcing (ZF) linear receiver 
* minimum-mean square error (MMSE) receiver
* exact-Integer-Forcing (eIF)
* Integer-Forcing (IF)

Once you have run the decoder, you can put together data to be plotted using the scrip: 
