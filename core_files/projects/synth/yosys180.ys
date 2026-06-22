# read design

read_verilog /home/vignesh/Desktop/projects/rtl/good_shift_reg.v

# generic synthesis
synth -top good_shift_reg

# mapping to mycells.lib
dfflibmap -liberty /home/vignesh/Desktop/foundary_files/osu_PDKs/osu018/osu018_stdcells.lib
abc -liberty /home/vignesh/Desktop/foundary_files/osu_PDKs/osu018/osu018_stdcells.lib

clean
flatten
# write synthesized design
write_verilog good_shift_reg_netlist18000.v


