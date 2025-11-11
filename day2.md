# Day2 - Good floorplan vs bad floorplan and introduction to library cells

## Floorplanning

### Define width and height

utilisation factor = area occupied by netlist/core area

aspect ratio = height / width

### Define location of preplaced cells

![](assets/2025-10-31-10-51-22-image.png)

![](assets/2025-10-31-10-52-21-image.png)

![](assets/2025-10-31-10-57-40-image.png)

## powerplanning

 NOTE: powerplanning is done normally in the floorplan stage, but in openlane it is done after CTS 

![](assets/2025-10-31-11-03-24-image.png)

## pin placement, blockage

![](assets/2025-10-31-11-08-28-image.png)

![](assets/2025-10-31-11-07-56-image.png)

# Floorplan Lab

### Run initial setup

```shell
cd Desktop/work/tools/openlane_working_dir/openlane
docker
./flow.tcl -interactive
package require openlane 0.9
prep -design picorv32a
```

### Run synthesis and floorplan

```shell
run_synthesis
run_floorplan
```

![](assets/2025-10-31-11-14-53-image.png)

![](assets/2025-10-31-11-16-39-image.png)

Calculate die area:

![](assets/2025-10-31-11-18-22-image.png)

area = 660685 x 671405 x 10^-6

area = 443587.212425 micrometer square

### Load floor plan in magic

cd to floorplan result directory and open the layout in magic with techlef, merged lef and def file

```shell
cd Desktop/work/tools/openlane_working_dir/openlane/designs/picorv32a/runs/17-03_12-06/results/floorplan/
magic -T /home/vsduser/Desktop/work/tools/openlane_working_dir/pdks/sky130A/libs.tech/magic/sky130A.tech lef read ../../tmp/merged.lef def read picorv32a.floorplan.def &
```

![](assets/2025-10-31-11-31-34-image.png)

## placement

types - global,detailed(legalisation - placing of stdcells in defined rows) happens here

1. Bind netlist with physical cells

2. placement
   
    ![](assets/2025-10-31-12-01-08-image.png)
   
    ![](assets/2025-10-31-12-03-13-image.png)

3. optomise placement - estimate wire length, cap. insert repeaters
   
    ![](assets/2025-10-31-12-17-25-image.png)

## congestion aware placement lab

1. invoke the placement step
   
   `run_placement`
   
   ![](assets/2025-10-31-12-27-57-image.png)

2. review placement in magic
   
   ```shell
   cd ~Desktop/work/tools/openlane_working_dir/openlane/designs/picorv32a/runs/17-03_12-06/results/placement/
   magic -T /home/vsduser/Desktop/work/tools/openlane_working_dir/pdks/sky130A/libs.tech/magic/sky130A.tech lef read ../../tmp/merged.lef def read picorv32a.placement.def &
   ```
   
   ![](assets/2025-10-31-12-30-56-image.png)
   
   ![](assets/2025-10-31-12-32-05-image.png)

## Cell design and characterisation

![](assets/2025-10-31-12-41-01-image.png)

eulers path - path that is being traced out only once

![](assets/2025-10-31-15-07-45-image.png)

chracterisation software - GUNA

characterisation - timing, power, noise

# Timing Characterisation

![](assets/2025-11-11-13-28-29-image.png)

propagation delay - `time(out_*__*thr) - time(in_*__*thr)`

transition time - `time(slew_high_rise_thr)-time(slew_low_rise_thr)`
