cd ~/Desktop/Viterbi/macro/bmu/pd
sed -i 's/viterbi_top\.sdc/bmu.sdc/g' mmmc.view

cat > run_bmu.tcl << 'EOF'
set init_verilog bmu_netlist.v
set init_top_cell bmu
set init_lef_file {../lef/sky130_scl_9T.tlef ../lef/sky130_scl_9T.lef ../lef/sky130_scl_9T_phyCells.lef}
set init_pwr_net VDD
set init_gnd_net VSS
set init_mmmc_file mmmc.view
init_design

floorPlan -r 1.0 0.78 2.0 2.0 2.0 2.0
globalNetConnect VDD -type pgpin -pin VDD -inst *
globalNetConnect VSS -type pgpin -pin VSS -inst *
sroute -connect { corePin } -nets { VDD VSS }
addStripe -nets { VDD VSS } -layer met4 -direction vertical -width 1.0 -spacing 1.0 -set_to_set_distance 12 -start_offset 2

place_opt_design
setNanoRouteMode -droutePostRouteSpreadWire false
routeDesign
verify_drc
verifyConnectivity

lefOut bmu.lef -stripePin -PGpinLayers {4} -specifyTopLayer 4
do_extract_model -view wc -format dotlib bmu_wc.lib
do_extract_model -view bc -format dotlib bmu_bc.lib
saveDesign bmu_done.enc
EOF

innovus -no_gui -overwrite -batch -files run_bmu.tcl
