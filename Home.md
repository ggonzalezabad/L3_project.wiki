Welcome to the SAO L3_project wiki!

Our intention is to create a flexible tool to create atmospheric L3 satellite data.
We intend to use a Gaussian approach to weight the pixels.

# Gonzalo tasks
1. Create L2 orbit list reader (done, I have added SAO_L3_variables_mod.f90, deallocate.f90 and read_l2_orbit.list.f90)
2. Create L3 output grid reader (lon, lat, alt). **Done!!!**
     2. New file: /src/read_output_grid.f90
     2. New type inside SAO_L3_type_mod: OUTPUT_GRID_TYPE
     2. New variables inside SAO_L3_variables_mod: TYPE(OUTPUT_GRID_TYPE) out_grid & out_ndim
     2. Comments:
         The code can take up to 5 grids(dimensions). They are all allocated on the fly. I have included the file grid_test.inp to provide an example of the format of this file; Brief description:  
First line --> number of grids  
Second line --> Name of grid one  
Third line --> Idx grid one & Number of points in grid 1  
Lines 4 till 4 + number of points in grid 1 --> Values for grid one (one in each line)  
Repeat 3 last lines till all grids are detailed.  
3. Allocate L3 output file variables. **Done!!!**  
    We need to discuss if we are loosing some flexibility by having 3 output data types, integer*4, real*4 and real*8. We may need to include SELECT CASE statements in too many locations. Discuss with Chris!!!!  
New TYPE defined in SAO_L3_type_mod: OUTPUT_L3_TYPE; new variables defined in SAO_L3_variables_mod: L3_output_L2 and L3_output_CTM.

# Chris tasks
Hi Chris I'm using only INTEGER*4 data types for the whole program. I may need to add some flexibility to deal with the HDF5 but for now I what to keep the program using only CHARACTER, INTEGER*4, REAL*4 and REAL*8