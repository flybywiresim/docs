<link rel="stylesheet" href="/stylesheets/bg.css">

# Cockpit Preparation

This guide will help you with preparing and powering up the Airbus A380.  
It includes images to help you understand the locations of all buttons and switches.

!!! warning "Disclaimer"
    <p style="color:coral;">This is for simulation purposes only.</p>

    The level of detail in this guide is meant to teach an Airbus A380 beginner to start the aircraft correctly.

    A *beginner* is defined as someone familiar with flying a GA aircraft or different types of airliners. Aviation 
    terminology and know-how is a requirement to fly any airliner, even in Microsoft Flight Simulator.

    This guide simplifies the process of starting the aircraft to accomodate beginners and the fact that this is a 
    simulation. More advanced sim pilots can use the [A380X SOP](../a380x-sop.md) directly. 

    When this guide refers to ATC it is referring to any Online ATC network but **NOT** the built-in ATC in the 
    simulator as this is very unrealistic and unreliable.
    
---

## Prerequisites

This guide assumes that your aircraft is in a cold and dark state at a gate.

[Download FlyByWire Checklist](../assets/sop/FBW_A380X_Checklist.pdf){ .md-button target=new }

## Pre-checks

??? tip "What and Why"
    Before starting the aircraft, we need to ensure that all switches are in the correct position.
    This is to prevent any damage to the aircraft systems and to ensure that the aircraft is ready for flight.

    (Of course, this is not an issue in the sim, but in real life it is crucial to check this!)

`ENGINE MASTER SWITCHES (1, 2, 3, 4) .................................. OFF`<br/>
`PARKING BRAKE (OR CHOCKS).............................................. ON`<br/>
`SPEED BRAKE LEVER .............................................. RETRACTED`<br/>
`FLAPS LEVER .................................................... RETRACTED`<br/>
`WEATHER RADAR ........................................................ OFF`<br/>
`ENGINE MODE SELECTOR ................................................ NORM`<br/>
`THRUST LEVERS ....................................................... IDLE`<br/>
`GEAR LEVER .......................................................... DOWN`<br/>
`WIPERS (BOTH) ........................................................ OFF`<br/>

??? tip "How and Where"
    [Flight Deck Overview](../../a380x-briefing/flight-deck){ .md-button }

    Use the Flight Deck Overview to locate the items mentioned above. The Flight Deck Overview is a
    clickable cockpit that will show you where each item is located.
    
    * [Engine Master Switches](../a380x-briefing/flight-deck/pedestal/engine-master.md)
    * [Parking Brake](../a380x-briefing/flight-deck/pedestal/parking-brake.md)
    * [Speed Brake Lever](../a380x-briefing/flight-deck/pedestal/speed-brake.md)
    * [Flaps Lever](../a380x-briefing/flight-deck/pedestal/flap-lever.md)
    * [Weather Radar](../a380x-briefing/flight-deck/pedestal/surveillance.md)
    * [Engine Mode Selector](../a380x-briefing/flight-deck/ovhd/eng-start.md)
    * [Thrust Levers](../a380x-briefing/flight-deck/pedestal/throttle.md)
    * [Gear Lever](../a380x-briefing/flight-deck/main-panel/center-right.md)
    * [Wipers](../a380x-briefing/flight-deck/ovhd/wiper.md)

After these pre-checks, we can start the aircraft starting with the initial power up.

---

## Initial Power Up

??? tip "What and Why?"
    The initial power up is the first step in starting the aircraft. This is where we turn on the batteries and external
    power to provide power to the aircraft systems.

    The batteries are the first source of power for the aircraft. The external power is used to provide power to the
    aircraft systems when the engines are not running. The aircraft needs at least two external power units to power the 
    whole electrical network.

`ALL BATTERIES (BAT 1, ESS BAT, BAT 2, APU BAT) ........................ ON`<br/>
`EXTERNAL POWER (2, 3, 1, 4) ........................................... ON`<br/>
`COCKPIT LIGHTING ............................................. AS REQUIRED`<br/>

??? tip "How and Where?"
    [Flight Deck Overview](../../a380x-briefing/flight-deck){ .md-button }

    Use the Flight Deck Overview to locate the items mentioned above. The Flight Deck Overview is a
    clickable cockpit that will show you where each item is located.
    
    * [Batteries](../a380x-briefing/flight-deck/ovhd/elec.md)
    * [External Power](../a380x-briefing/flight-deck/ovhd/elec.md)
    * [Cockpit Lighting](../a380x-briefing/flight-deck/pedestal/cockpit-lighting.md)
    * [Glareshield Lighting](../a380x-briefing/flight-deck/glareshield/glare-underside.md)

## Fire Tests and APU Startup

??? tip "What and Why?"
    The fire tests are done to ensure that the fire detection system is working correctly.

    The APU startup is done to provide power and bleed air to the aircraft systems when the engines are not running.

    Turning on and setting up the radios at this point is also important in case of any emergencies.

`RMP 1 and 2 ........................................................... ON`<br/>
`STANDBY RADIO NAVIGATION ............................................. OFF`<br/>
`COMMUNICATION FREQUENCIES ........................................... TUNE`<br/>
`INTERPHONE RECEPTION ...................................... RELEASE/ADJUST`<br/>
`APU FIRE ............................................ CHECK IN and GUARDED`<br/>
`APU AGENT ............................................................ OFF`<br/>
`ENGINE 1/2/3/4 FIRE.................................. CHECK IN and GUARDED`<br/>
`ENGINE 1/2/3/4 AGENT 1 and 2 ......................................... OFF`<br/>
`FIRE TEST .......................................................... PRESS`<br/>
??? note "Fire Test Result"
    Verify that the fire detection systems and extinguishing systems are functional by pressing and holding down the test button for some seconds and checking the following items:

    A constant repetitive chime sound, the master warning light (left and right side) flashes on the glareshield, the ECAM displays the engine fire alert messages (ENG 1 FIRE, ENG 2 FIRE, ENG 3 FIRE, ENG 4 FIRE, MLG BAY FIRE, APU FIRE), all engine fire pushbuttons and the auxiliary power unit fire pushbutton display in red, the squib light of the engine and apu agent pushbuttons illuminates, the disch light of the engine and auxiliary power unit agent pushbuttons illuminates and all fire lights on the engine master levers illuminate.

`APU MASTER SWITCH ..................................................... ON`<br/>
`APU START ............................................................. ON`<br/>
??? note "APU Start"
    You can monitor the APU start on the SD APU page which comes up automatically when the APU is started. Once the APU 
    is running, the APU page will switch back to the previous page. 

    The APU page should look similar to this now:

    ![APU Page](../assets/beginner-guide/02_cockpit-preparation/sd-apu-page.png){loading=lazy}

`EXTERNAL POWER .................................................... AS REQ`<br/>
??? note "External Power"
    It is recommended to keep the external power units to ON to reduce the APU load in hot weather conditions.

??? tip "How and Where?"
    [Flight Deck Overview](../../a380x-briefing/flight-deck){ .md-button }

    Use the Flight Deck Overview to locate the items mentioned above. The Flight Deck Overview is a
    clickable cockpit that will show you where each item is located.
    
    * [RMP 1 and 2](../../a380x-briefing/flight-deck/pedestal/rmp)
    * [Standby Radio Navigation](../../a380x-briefing/flight-deck/pedestal/rmp)
    * [Communication Frequencies](../../a380x-briefing/flight-deck/pedestal/rmp)
    * [Interphone Reception](../../a380x-briefing/flight-deck/pedestal/rmp)
    * [APU Fire](../a380x-briefing/flight-deck/ovhd/apu-fire.md)
    * [Engine Fire](../a380x-briefing/flight-deck/ovhd/eng-fire.md)
    * [APU Master Switch](../a380x-briefing/flight-deck/ovhd/apu.md)
    * [APU Start](../a380x-briefing/flight-deck/ovhd/apu.md)
    * [External Power](../a380x-briefing/flight-deck/ovhd/elec.md)

## Cockpit Preparation Flow

The cockpit preparation flow is an easy way to remember the steps to startup and setup the aircraft correctly.
It follows a flow starting on the overhead panel on the left buttom moving up and then to the right.
Then it continues the flow on the main panel starting and moving to the pedestal, setting up the FMS to then continue
to the glareshield. At last the lateral consoles are checked and set up.

Normally, the flow is done by the two pilots in the cockpit. The First Officer (FO) does the overhead panel, main panel, 
pedestal, and his side of the cockpit for the glareshield, lateral consoles and his MFD. 

The Captain does his side of the cockpit for the glareshield and lateral consoles and his MFD.

In the simulator, we are usually alone, so we will do the flow on our own.

![img.png](../assets/beginner-guide/02_cockpit-preparation/flow-pattern.png)

1. Overhead Panel from left to right and bottom to top - prepare
2. Main Instrument Panel - prepare
3. Pedestal - prepare
4. MFD (see [Preparing the FMS](03_preparing-fms.md))
5. Glareshield - set and crosscheck 
6. Lateral Consoles - Oxygen Mask Test
7. Windows - check closed/locked
8. PFD/ND - check

## Overhead Panel

??? tip "What and Why?"
    We scan the overhead panel from left to right and bottom to top to ensure that all switches are in the correct 
    position.

### Overhead Panel Left (bottom to top)

`ALL WHITE LIGHTS ..................................................... OFF`<br/>
`RECORDER GROUND CTL (INOP)............................................. ON`<br/>
`EVAC CAPT/CAPT & PURS (INOP)......................................... CAPT`<br/>
`PROBE & WINDOW HEAT ................................................. AUTO`<br/>
`ADIRS ALL IR MODE .................................................... NAV`<br/>
??? note "ADIRS Alignment"
    It is recommended to align the inertial references as soon as possible. The initialization may take some time.
    It is also recommended to complete a full alignment if this is the first flight of the day, the flight crew has
    changed, the GPS is not available to all segments in the flight, or that the pilot expects long segments with low
    NAVAID coverage. It is recommended to perform a fast alignment for all other flight conditions.
!!! tip
    If the IRs are already aligned from a previous flight and a full alignment is not required:

    1. Ensure the aircraft is completely stationary with the parking brake set.
    2. Turn **IR 1**, **IR 2**, and **IR 3** mode selectors to **OFF** and back to **NAV** within **5 seconds** (in sequence `1`, `2`, `3`).
    3. Wait approximately 30–60 seconds for the alignment to complete and confirm the updated position on the MFD (`POSITION / IRS`).

    *Note: Leaving an IR mode selector in **OFF** for more than 5 seconds will initiate a full alignment. 
`EMERGENCY LOCATOR TRANSMITTER (INOP) ............................... ARMED`<br/>

??? tip "How and Where?"
    [Flight Deck Overview](../../a380x-briefing/flight-deck){ .md-button }

    Use the Flight Deck Overview to locate the items mentioned above. The Flight Deck Overview is a
    clickable cockpit that will show you where each item is located.
    
    * [All White Lights](../a380x-briefing/flight-deck/overviews/ovhd.md)
    * [Recorder Ground Control](../a380x-briefing/flight-deck/ovhd/rcdr-evac.md)
    * [Evacuation](../a380x-briefing/flight-deck/ovhd/rcdr-evac.md)
    * [Probe and Window Heat](../a380x-briefing/flight-deck/ovhd/adirs.md)
    * [ADIRS](../a380x-briefing/flight-deck/ovhd/adirs.md)
    * [ELT](../a380x-briefing/flight-deck/ovhd/elt.md)

### Overhead Panel Center (bottom to top)

`STROBE .............................................................. AUTO`<br/>
`BEACON ............................................................... OFF`<br/>
`NAV ....... ........................................................... ON`<br/>
`REMAINING EXTERIOR LIGHTS .....................................AS REQUIRED`<br/>
`SEAT BELTS ............................................................ ON`<br/>
`NO MOBILE ........................................................... AUTO`<br/>
`EMERGENCY EXIT LIGHTS ................................................ ARM`<br/>
`ENGINE STARTER ...................................................... NORM`<br/>
`APU BLEED ............................................................. ON`<br/>
??? note "APU BLEED"
    It is not recommended to use the auxiliary power unit bleed system if a high-pressure ground air unit is connected to
    the aircraft. This can be checked on the bleed page of the system display. If there is pressure in the bleed air
    system, the high-pressure ground air unit is connected.
`XBLEED .............................................................. AUTO`<br/>
`AIR FLOW ............................................................ NORM`<br/>
??? note "AIR FLOW"
    The bleed system works with the flight management system. If there is no number of passengers entered into the
    flight-management-system, the airflow will be automatically set the air flow like when the value entered is the maximum
    number of passengers. If the number of passengers is entered, the airflow will automatically adjust to that number.
`CKPT ......................................................... AS REQUIRED`<br/>
`CABIN ........................................................... PURS SEL`<br/>
`TRIM TK FEED ........................................................ AUTO`<br/>
`MAINTENANCE PANEL ALL LIGHTS.......................................... OFF`<br/>

??? tip "How and Where?"
    [Flight Deck Overview](../../a380x-briefing/flight-deck){ .md-button }

    Use the Flight Deck Overview to locate the items mentioned above. The Flight Deck Overview is a
    clickable cockpit that will show you where each item is located.
    
    * [Strobe](../a380x-briefing/flight-deck/ovhd/ext-lt.md)
    * [Beacon](../a380x-briefing/flight-deck/ovhd/ext-lt.md)
    * [Nav](../a380x-briefing/flight-deck/ovhd/ext-lt.md)
    * [Remaining Exterior Lights](../a380x-briefing/flight-deck/ovhd/ext-lt.md)
    * [Seat Belts](../a380x-briefing/flight-deck/ovhd/signs.md)
    * [No Mobile](../a380x-briefing/flight-deck/ovhd/signs.md)
    * [Emergency Exit Lights](../a380x-briefing/flight-deck/ovhd/signs.md)
    * [Engine Starter](../a380x-briefing/flight-deck/ovhd/eng-start.md)
    * [APU Bleed](../a380x-briefing/flight-deck/ovhd/air.md)
    * [X Bleed](../a380x-briefing/flight-deck/ovhd/air.md)
    * [Air Flow](../a380x-briefing/flight-deck/ovhd/air.md)
    * [Cockpit](../a380x-briefing/flight-deck/ovhd/air.md)
    * [Cabin](../a380x-briefing/flight-deck/ovhd/air.md)
    * [Trim Tank Feed](../a380x-briefing/flight-deck/ovhd/fuel.md)
    * [Maintenance Panel](../a380x-briefing/flight-deck/ovhd/maintenance.md)

### Overhead Panel Right (bottom to top)

`CARGO AIR COND ............................................... AS REQUIRED`<br/>
`RADIO MANAGEMENT PANEL 3 .............................................. ON`<br/>
`STBY RAD NAV ......................................................... OFF`<br/>
`CVR TEST (INOP) .................................................... PRESS`<br/>

??? tip "How and Where?"
    [Flight Deck Overview](../../a380x-briefing/flight-deck){ .md-button }

    Use the Flight Deck Overview to locate the items mentioned above. The Flight Deck Overview is a
    clickable cockpit that will show you where each item is located.
    
    * [Cargo Air Conditioning](../a380x-briefing/flight-deck/ovhd/cargo-air.md)
    * [Radio Management Panel 3](../../a380x-briefing/flight-deck/ovhd/rmp)
    * [Standby Radio Navigation](../../a380x-briefing/flight-deck/pedestal/rmp)
    * [CVR Test](../a380x-briefing/flight-deck/ovhd/cvr.md)
   
## Main Instrument Panel

`SWITCHING PANEL ..................................................... NORM`<br/>
`INTEGRATED STANDBY INSTRUMENT SYSTEM ............................... CHECK`<br/>
`LANDING GEAR GRAVITY SYSTEM .......................................... OFF`<br/>
`CLOCK ...........................................CHECK and SET AS REQUIRED`<br/>
`ANTI SKID (A-SKID) .................................................... ON`<br/>

??? tip "How and Where?"
    [Flight Deck Overview](../../a380x-briefing/flight-deck){ .md-button }

    Use the Flight Deck Overview to locate the items mentioned above. The Flight Deck Overview is a
    clickable cockpit that will show you where each item is located.
    
    * [Switching Panel](../a380x-briefing/flight-deck/main-panel/switching.md)
    * [Integrated Standby Instrument System](../a380x-briefing/flight-deck/main-panel/isis.md)
    * [Landing Gear Gravity System](../a380x-briefing/flight-deck/main-panel/gravity-gear.md)
    * [Clock](../a380x-briefing/flight-deck/main-panel/center-right.md)
    * [Anti Skid](../a380x-briefing/flight-deck/main-panel/center-right.md)

## Pedestal

`PARKING BRAKE ........................................................ ON`<br/>
`BODY ACCUMULATOR PRESSURE (INOP)......................... CHECK/REINFLATE`<br/>
`THRUST LEVERS ...................................................... IDLE`<br/>
`THRUST REVERSE LEVERS ............................................ STOWED`<br/>
`ENGINE MASTER SWITCHES (1, 2, 3, 4) ................................. OFF`<br/>
`COCKPIT DOOR SWITCH (INOP).......................................... NORM`<br/>
`ATC CLEARANCE .....................................................OBTAIN`<br/>
??? note "Requesting ATC IFR Clearance"
    Before departing for the flight, we must obtain an IFR clearance from ATC. The clearance may be obtained from
    clearance delivery or another specific frequency, depending on the airport and available services.

    If you are not flying on a network and are using the built-in ATC menu, simply find the appropriate selection in the
    menu and request for IFR clearance.

    Clearances will usually provide the following information below. As a pilot, you would need to read back the 
    clearance correctly or acknowledge it if using the built-in ATC menu.

    * Cleared to the destination via specified route in the filed flight plan.
    * Initial cleared altitude after departure.
    * Assigned SID for departure OR radar vectors
    * Assigned departing runway.
    * Transponder/squawk code.
    * Departure frequency.

    Additional reading material: [The CRAFT mnemonic](https://en.wikipedia.org/wiki/CRAFT_(aviation)){target=new}
  
`NAVIGATION CHARTS ............................................... PREPARE`<br/>
`MFD SURVEILLANCE DEFAULT SETTINGS................................. SELECT`<br/>
??? note "MFD Surveillance Default Settings"
    ### MFD Surveillance Default Settings
    
    Verify on the Multi-Function Display (MFD) Surveillance page that the transponder is set to AUTO, the squawk code
    is as per ATC, the TCAS is set to TA/RA and Norm, all TAWS modes are ON, and the weather radar is set to AUTO, the
    elevation/tilt to AUTO, Mode set to WX, TURB set to AUTO, GAIN set to AUTO, WX ON VD set to ON and PRED W/S to AUTO)

    In the MFD Surveillance page, you can set the squawk code by clicking on the `SQWK` field and typing in the assigned 
    code and confirm with ENTER. Then click on the AUTO button to activate the squawk code. 

    MFD Surveilance Page:<br/>
    ![img.png](../assets/beginner-guide/02_cockpit-preparation/fms-surv-default.png)

??? tip "How and Where?"
    [Flight Deck Overview](../../a380x-briefing/flight-deck){ .md-button }

    Use the Flight Deck Overview to locate the items mentioned above. The Flight Deck Overview is a
    clickable cockpit that will show you where each item is located.
    
    * [Parking Brake](../a380x-briefing/flight-deck/pedestal/parking-brake.md)
    * [Body Accumulator Pressure Check](../a380x-briefing/flight-deck/main-panel/center-right.md)
    * [Thrust Levers](../a380x-briefing/flight-deck/pedestal/throttle.md)
    * [Thrust Reverse Levers](../a380x-briefing/flight-deck/pedestal/throttle.md)
    * [Engine Master Switches](../a380x-briefing/flight-deck/pedestal/engine-master.md)
    * [Cockpit Door Switch](../a380x-briefing/flight-deck/pedestal/cockpit-door.md)
    * [MFD](../a380x-briefing/flight-deck/main-panel/mfd.md)

At this point, the Flight Management System (FMS) should be initialized.
See [Preparing the MFD](03_preparing-fms.md) for more information.

## Glareshield

`INTEGRAL LIGHTS ............................................. AS REQUIRED`<br/>
`BAROMETRIC REFERENCE ................................................ SET`<br/>
`NAVIGATION DISPLAY (ND) MODE AND RANGE ........................... AS REQ`<br/>
`WEATHER RADAR ............................................... AS REQUIRED`<br/>
`OTHER EFIS OPTIONS .......................................... AS REQUIRED`<br/>
`FLIGHT DIRECTOR ...................................................... ON`<br/>
`NORTH REF ........................................................... MAG`<br/>
??? note "North Reference"
    It is recommended to ensure that the “TRUE” message does not appear on the primary flight display or on the HDG/TRK
    display.
`SPD, HDG, V/S display .......................................... DEFAULTS`<br/>
`ALTITUDE display .................... INITIAL EXPECTED CLEARANCE ALTITUDE`<br/>

??? tip "How and Where?"
    [Flight Deck Overview](../../a380x-briefing/flight-deck){ .md-button }

    Use the Flight Deck Overview to locate the items mentioned above. The Flight Deck Overview is a
    clickable cockpit that will show you where each item is located.
    
    * [Integral Lights](../a380x-briefing/flight-deck/glareshield/glare-underside.md)
    * [Barometric Reference](../a380x-briefing/flight-deck/glareshield/efis.md)
    * [Navigation Display](../a380x-briefing/flight-deck/glareshield/efis.md)
    * [Weather Radar](../a380x-briefing/flight-deck/glareshield/efis.md)
    * [Other EFIS Options](../a380x-briefing/flight-deck/glareshield/efis.md)
    * [Flight Director](../a380x-briefing/flight-deck/glareshield/afs.md)
    * [North Reference](../a380x-briefing/flight-deck/glareshield/afs.md)
    * [SPD, HDG, V/S Display](../a380x-briefing/flight-deck/glareshield/afs.md)
    * [Altitude Display](../a380x-briefing/flight-deck/glareshield/afs.md)

## Lateral Consoles

`OXYGEN MASKS TEST (INOP)......................................... PERFORM`<br/>
`DOOR SD PAGE REGUL PR LO indication ................. CHECK NOT DISPLAYED`<br/>
`SLIDING WINDOWS LOCKED .................................... CLOSED/LOCKED`<br/>

??? tip "How and Where?"
    [Flight Deck Overview](../../a380x-briefing/flight-deck){ .md-button }

    Use the Flight Deck Overview to locate the items mentioned above. The Flight Deck Overview is a
    clickable cockpit that will show you where each item is located.
    
    * [Door SD Page](../a380x-briefing/flight-deck/main-panel/sd.md)
    * [Sliding Windows](../a380x-briefing/flight-deck/overviews/lateral-console.md)


## Pilot Briefing

As the last step the pilots would conduct the takeoff briefing:

`TAKE OFF BRIEFING ............................................... PERFORM`<br/>

---

This concludes the *Cockpit Preparation* guide.

Continue with [Preparing the FMS](03_preparing-fms.md).













