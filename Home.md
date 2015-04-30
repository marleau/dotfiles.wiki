# Upgrade log for TNCT12 (2.2B60P25 > 3.0B101)

## Recipes

Copied from TNCT11:
- PCHMSION140X3_B
- PCHMSION140X3_BC
- PCHMSION140X3_C
- PCHMSION200_B
- PCHMSION200_BC
- PCHMSION200_C
- PCHMSION210_B
- PCHMSION210_BC
- PCHMSION210_C
- PCHMSION215_B
- PCHMSION215_BC
- PCHMSION215_C
- PCPESIONC110X1_B
- PCPESIONC110X1_BC
- PCPESIONC110X1_C
- PCPESIONC260_B
- PCPESIONC260_BC
- PCPESIONC260_C
- PCPESIONC330_B
- PCPESIONC330_BC
- PCPESIONC330_C
- PCPESIONC390_B
- PCPESIONC390_BC
- PCPESIONC390_C
- PCPESIONC400_B
- PCPESIONC400_BC
- PCPESIONC400_C
- PCPESIONC480_B
- PCPESIONC480_BC
- PCPESIONC480_C
- SYSTEM_PC_B
- SYSTEM_PC_BC
- SYSTEM_PC_C
- SiO2 Conditioning_B
- SiO2 Conditioning_C
- T_VPD_B
- T_VPD_C

## DCVD2/DCVD3

### Settings

"Leak Check" screen
- Duration = 300 sec
- Primary Leak Check Override Set = "Chamber and Gas Lines - Static"

### Programs

Copied programs from 2.2 into 3.0:
- P_HMSION
- P_HMSION_2X3
- P_HMSION_2X3_STEP2
- P_PESION
- P_PESION_STEP2
- CVD-D ARL Second Precoat

Imported override set from 2.2 into 3.0:
- CVD-D SiO2 Prep & Precoat
- CVD-D RPC Clean
  
Copied override set from TNCT11:
- Program "CVD-D SiO2 Deposition (IOC) New"
  - SiO2 Conditioning
  - T_VPD

Program "CVD-D RPC Clean"
  - do_lp_clean = true
  - skip_accumulation_check = true
  
Program "CVD-D Leak Check"
- Add Pre Action > Setup Leak Check > Pump Delay
  - Min Exec Time = 60 sec
  - Starting conditional = True
  - Ending conditional = cham_10torr_gauge.isInRange(-1 Torr, 0.1 Torr)
  
Program "CVD-D Go To Standby Pressure"
- Step "Flow Gas"
  - Added command, dcvd.manifold_a.flow(N2, n2_flow)
  
Program "CVD-D Prepare for Transfer"
- Changed mb_n2_flow from 5000 to 2500

## ILL/OLL

### Lists

List "Dummy Get Ready List"
- Matched structure with 2.2
  - Added 5 Pump Vent cycle steps before final vent and pump down
- Used default program "Loadlock Pump Vent Cycle - ATM Door OC" instead of user program "Loadlock Pump Vent Cycle Door Close"

List "Default Standby List"
- Did not match with 2.2
- The Pump Vent Cycles in 2.2 "Default Standby List" replaced with Pump Vent Clean feature

### Settings

"Pump Vent Clean" screen:
- Checked "Run Pump Vent Clean After Standby Timer has Expired"
- Unchecked "Flush Enable"
- Checked "PumpVentCycle Enable"
- "Numbers of PumpVentCycle" = 20
- Unchecked "Cycle ATM Door After Vent"

## OLL

### Programs

Changes needed for Slow Vent kit
- Changes made according to 202-187405-001_A on following programs:
  - Cycle Test - OLL-ATM door OC 10X
  - Cycle Test - OLL-Pump Vent 10X
  - OLL Pump Vent Cycle - ATM Door OC
  - OLL Pump Vent Cycle
- Program "Out-Bound Loadlock Vent"
  - Vent and Cool Wafers >  Vent with Cooling Gas > Timeout
    - Original: 10 sec
    - New: 20 sec
  - Vent and Cool Wafers > Cool Wafers > Cool Wafers > Wafer Cooling Delay >  Wafer Cooling Delay > Min Exec Time
    - Original: Request, outboundloadlock.getCoolTime()
    - New: Constant, 10 sec