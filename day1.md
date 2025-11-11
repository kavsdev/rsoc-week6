# DAY1 – openlane intro and setup

openlane simplified RTL to gds flow

![](assets/2025-10-31-08-06-02-image.png)

skywater130 - 6 routing layers

Strive by efabless - family of open everything SoCs - open pdk, open eda, open rtl

openlane ASIC flow

![](assets/2025-10-31-08-14-31-image.png)

DFT - Fault

while routing, antenna effect can be formed. 

2 solutions - bridging attaches a higher layer intermediary, insert antenna diode cell to leak away charges

## Design prep steps

1. change working directory `cd Desktop/work/tools/openlane_working_dir/openlane`

2. start the openlane docker `docker`
   
   NOTE: this command is already aliased to `alias docker='docker run -it -v $(pwd):/openLANE_flow -v $PDK_ROOT:$PDK_ROOT -e PDK_ROOT=$PDK_ROOT -u $(id -u $USER):$(id -g $USER) efabless/openlane:v0.21'` in the openlane vdi.
   use `/docker` for running normal docker commands
   
   ![](assets/2025-10-31-09-35-24-image.png)

3. run the interacticve flow and set the package to 0.9
   
   ```shell
   ./flow.tcl -interactive
   package require openlane 0.9
   ```

## Run synthesis

1. run the prep step and finally run synthesis
   
   ```shell
   prep -design picorv32a
   run_synthesis
   ```

2. exit open lane, exit docker shell
   
   ```shell
   exit
   exit
   ```
   
    ![](assets/2025-10-31-09-39-53-image.png)

## Flop Ratio

Flop ratio = DFF/total cells = 1613/14876 = 10.8%

![](assets/2025-10-31-09-48-05-image.png)

## Reports

![](assets/2025-10-31-09-50-51-image.png)

![](assets/2025-10-31-09-51-14-image.png)
