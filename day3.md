# Day3 - Design library cell using Magic Layout and ngspice characterization

## Lab

### IO Placer

- change IO mode from 1 to 2
  
  `set ::env(FP_IO_MODE) 2`

- run floorplan again
  
  `run_floorplan`
  
  ![](assets/2025-11-11-15-20-05-image.png)
  
  ![](assets/2025-11-11-15-18-44-image.png)

### Characterisation of inverter

1. load the inverter into magic
   
   ```shell
   cd Desktop/work/tools/openlane_working_dir/openlane
   
   git clone https://github.com/nickson-jose/vsdstdcelldesign
   
   cd vsdstdcelldesign
   
   cp /home/vsduser/Desktop/work/tools/openlane_working_dir/pdks/sky130A/libs.tech/magic/sky130A.tech .
   
   magic -T sky130A.tech sky130_inv.mag &
   ```
   
   ![](assets/2025-11-11-16-13-59-image.png)

2. undestand the circuit layour
   
   ![](assets/2025-11-11-16-20-07-image.png)
   
   ![](assets/2025-11-11-16-20-37-image.png)
   
   ![](assets/2025-11-11-16-22-20-image.png)

3. extract and convert to spice format
   
   ![](assets/2025-11-11-16-44-04-image.png)

4. modify the spice netlist for simulation
   
   ![](assets/2025-11-11-17-24-55-image.png)

5. run simulation
   
   ![](assets/2025-11-11-17-29-33-image.png)

6. calculations
   
   1. rise transition time = 2.24838 − 2.18742 = 0.06096ns = 60.96ps
   2. fall transition time =  4.0832 - 4.0541 = 0.0291ns = 29.10ps
   3. rise cell delay = 1.65V
   4. fall cell  delay = 1.65V

# Lab - solve DRC

1. download and setup drc_test folder
   
   ```shell
   cd ~
   wget http://opencircuitdesign.com/open_pdks/archive/drc_tests.tgz
   tar xfz drc_tests.tgz
   cd drc_tests
   magic -d XR &
   ```

2. 
