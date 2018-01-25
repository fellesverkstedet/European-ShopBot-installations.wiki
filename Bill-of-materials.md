This is the bill of materials for the hardware we used in the [protoype](https://github.com/fellesverkstedet/European-ShopBot-installations/wiki/Prototype-%231). Testing has been super successful, but there might other components that are more optimal. The Sick safety components are very high quality, but also quite expensive.

### Sick safety

* [FX3-CPU320002](https://www.sick.com/se/en/senscontrol-safe-control-solutions/safety-controllers/flexi-soft/fx3-cpu320002/p/p340944) 1pcs - The brain of the safety system
* [Mini-USB to USB 3](https://www.sick.com/se/en/connection-cable-28male-connector-male-connector29/p/p314729) 1pcs -  USB cable for programming the brain
* [FX3-MPL100001](https://www.sick.com/se/en/fx3-mpl100001/p/p315317) 1pcs - System plug for the brain
* [FX3-XTIO84002](https://www.sick.com/se/en/senscontrol-safe-control-solutions/safety-controllers/flexi-soft/fx3-xtio84002/p/p80480) 1pcs - I/O module for safety connections with 8 safe inputs and 4 safe outputs *(reading door and window sensors, e-stops etc.)*
* [FX3-XTDS84002](https://www.sick.com/se/en/senscontrol-safe-control-solutions/safety-controllers/flexi-soft/fx3-xtds84002/p/p316848) 1pcs - I/O module for safety connections with 8 safe inputs
* [FX0-STIO68002](https://www.sick.com/se/en/senscontrol-safe-control-solutions/safety-controllers/flexi-soft/fx0-stio68002/p/p316849) 1pcs - I/O module for unsafe connections *(controlling lights etc.)*
* [ES11-SC4D8](https://www.sick.com/se/en/safety-switches/safety-command-devices/es11/es11-sc4d8/p/p339946) 1pcs - Emergency stop and reset module for outside machine room
* [DOL-1208-G10MA](https://www.sick.com/se/en/dol-1208-g10ma/p/p315102) 1pcs - Cable for the e-stop and reset module
* [ES21-SA13H1](https://www.sick.com/se/en/safety-switches/safety-command-devices/es21/es21-sa13h1/p/p349546) 3pcs - Emergency stop buttons for inside machine room
* [M20 gland](https://www.sick.com/se/en/m20-gland/p/p315311) - 3pcs - For dust proofing wire opening in the e-stops
* [TR4-SFM10P](https://www.sick.com/se/en/safety-switches/non-contact-safety-switches/tr4-direct/tr4-sfm10p/p/p291662) 2 pcs - Non-contact safety switches for window and door
* [PS95WE24V](https://www.sick.com/se/en/ps95we24v/p/p45352) 1pcs - 24v power supply to ensure reliable power to the safety hardware *(maybe overkill)*

Approximate total cost from Sick = 1900,- Euro excluding VAT


### Elfa distrelec

* [DIN Rail](https://www.elfadistrelec.no/en/top-hat-rail-pierced-250-35-mm-1207639-phoenix-contact-1207639) 2pcs - Standardized rail for mounting of industrial components
* [Terminal block double heigth](https://www.elfadistrelec.no/en/terminal-block-blue-mm-weidmueller-a2t-bl-1547620000/p/30092697) 30pcs - For robust and clean connections on DIN rail
* [Terminal block end plate](https://www.elfadistrelec.no/en/end-plate-88-43-mm-blue-weidmueller-aep-2t-bl-1547700000/p/30092794) 1pcs - For capping the last terminal block in the row
* [Terminal block PE](https://www.elfadistrelec.no/en/terminal-block-green-yellow-mm-weidmueller-a2t-pe-1547680000/p/30092700) 2pcs - for protective earth connections
* [Relay module](https://www.elfadistrelec.no/en/relay-module-weidmueller-trz-24vdc-1co/p/30094808) 8pcs - For controlling 24v signal to ShopBot contactors, e-stop input, alarm clear, spindle fan
* [End bracket](https://www.elfadistrelec.no/en/end-bracket-56-47-mm-beige-1061200000-weidmueller-wew-35/p/14828737) 4pcs - For securing components from shifting sideways on DIN rail
* [Circuit Breaker 6 A 2 B](https://www.elfadistrelec.no/en/circuit-breaker-schneider-electric-a9f06206/p/11085993) 1pcs - For protecting the safety hardware from over-current
* [Wire 0.75 mm² blue](https://www.elfadistrelec.no/my-account/order-history/order-details/1002072700?no-cache=true) - 1pcs - For wiring all 24V connections *(remember to crimp both ends of each wire)*
* [Wire 1.5 mm² black](https://www.elfadistrelec.no/en/tri-rated-wire-50-mm-black-copper-bare-pvc-rnd-cable-rnd-475-00535/p/30098290) 1pcs - For wiring 220V to the fuse and 24V power supply *(remember to crimp both ends of each wire)*
* [Cross connector 48.7 x 48.7 mm](https://www.elfadistrelec.no/en/cross-connector-48-48-mm-orange-series-weidmueller-zqv-5n-10-1527690000/p/30092858) 2pcs - For elegant and clear jumping off connections between terminal block *(for instance to spread 24v and 0v to multiple devices)*

Approximate total cost from Elfa distralec = 300,- Euro excluding VAT

### Elfa distrelec - recommended tools

* [Crimp set](https://www.elfadistrelec.no/en/crimp-set-weidmueller-902878/p/18048067?no-cache=true) 1pcs - Crimping wires is important for safe and robust wiring
* [Crimping pliers](https://www.elfadistrelec.no/en/crimping-pliers-for-end-sleeves-ferrules-hex-crimping-of-wire-end-ferrules-404-08-10-mm-knipex-97-53-14-sb/p/18054635) 1pcs

Approximate total cost crimping package = 450,- Euro excluding VAT

### Misc electronics

* Inductive proximity/limit switch *(High end version can be bought from ShopBot tools or cheap version from Aliexpress)*

### Misc hardware

* M5 screw and nuts - For mounting bracket for Z axis limit switch, probing plate, and DIN rails to alu backplate.
* Wire and pulley - for floating the safety window
* Counterweight - to help the safety window float
* Rollers - For easy loading and loading of sheets

### Misc materials

* 10mm aluminium stock - For milling Z axis bit probe plate, Z axis limit switch , backplate for DIN rails in electronics cabinet
* 5-8mm polycabronate or PMMA for safet window *(we reccomend three layers with air inbetween)*
* OSB, plywood or other construction material of choice to build the actual front wall and room around the ShopBot
* Door and hinges *(the door gives easy access to the machine room for screwing hold down screws, vacuum cleaning etc.)*

### Approximate total cost hardware and materials
+-3000,- Euro excluding VAT
