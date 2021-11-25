# under development

# Intro 

The camera uses various different types of screws, off the shelf parts, and stock material. This is the place to keep links and documentation regarding the materials necessary, other than the 3d printed components

Wherever possible I have linked to the exact source of the part I used, I had a pretty painless experience buying these parts, but I can't make any guarantees, buy at your own risk.

## Motors

The motors used are [these](https://www.aliexpress.com/item/33014187601.html?spm=a2g0s.9042311.0.0.27424c4dm1atrA). Get the highest voltage lowest RPM you can for maximum torque.

## Shutter

The shutter used is [this miniature shutter](https://www.aliexpress.com/item/4000095046630.html?spm=a2g0n.orderlist-amp.item.4000095046630&aff_trace_key=&aff_platform=msite&m_page_id=759amp-zAFr9Yg7RfXAYhLike5Vag1626657720317&browser_id=&is_c=) the shutter needs to be modified, as it's too large to fit in the camera. Some of the plastic casing needs to be trimmed down. tutorial steps are here [unfinished]


## Switch

The on-off switch used is a [RND 210-00471 Sub-Miniature Toggle Switch ON-ON](https://www.distrelec.ch/en/sub-miniature-toggle-switch-on-on-1co-rnd-components-rnd-210-00471/p/30103456). A proper on-off switch could be used instead, they just didn't stock the on-off variant at my local supplier.

This seems to be the same switch under a different brand [Mouser EU link](https://eu.mouser.com/ProductDetail/Dailywell/2MS1T1B3M2QES?qs=sGAEpiMZZMsqIr59i2oRctb6RMCImkOCkp8EXTRwNbY%3D)
[Mouser US link](https://www2.mouser.com/ProductDetail/Dailywell/2MS1T1B3M2QES?qs=sGAEpiMZZMsqIr59i2oRctb6RMCImkOCkp8EXTRwNbY=)



## Buttons

The shutter button is this [TE 1-1825027-7](https://www2.mouser.com/ProductDetail/TE-Connectivity-PB/1-1825027-7?qs=f77SmbfBTEqvrOH32rsDWQ%3D%3D) it has a relatively long plastic bit which helps.

## Rotary Encoder

[12 Step Rotary encoder from sparkfun](https://www.sparkfun.com/products/9117), it's the smallest I could find, without having to build my own.

## Display

[I used these 0.91" OLED displays](https://www.aliexpress.com/item/32672229793.html?spm=a2g0s.9042311.0.0.27424c4dZDRKVW) - there seems to be some variability in these. The ones from this distributor seemed to work very well, but I had a lot of issues with seemingly the exact same display from a different vendor, would work on USB power but would shut off on battery power.

## Connectors

IR LED Pogo Pins for the back [here](https://www.aliexpress.com/item/4000105449819.html?spm=a2g0s.9042311.0.0.27424c4deWGiCr)
Pogo Pin for the body [here](https://www.aliexpress.com/item/4000528572282.html?spm=a2g0s.9042311.0.0.27424c4deWGiCr)
Shutter plate and body connector [here](https://www.aliexpress.com/item/4000203259512.html?spm=a2g0s.9042311.0.0.27424c4deWGiCr)

## IR sensor

The camera uses an [Miniature Reflective Infrared Optical Sensor](https://www.adafruit.com/product/3930), you have to take it apart from its casing to separate the two pieces, ir led and ir sensor, you place the ir led in the back and the sensor in the camera. This acts as the frame counting mechanism.
Detailed walkthrough here(unfinished)
 

## Batteries

The camera uses 4 [14250 lithium batteries ](https://www.aliexpress.com/item/32892705121.html?spm=a2g0s.9042311.0.0.27424c4dmjzmrv)

As battery connectors I used these [18650 connectors](https://www.aliexpress.com/item/32814146088.html?spm=a2g0s.9042311.0.0.27424c4dr8l1TF), because in one of the earlier versions of the camera I was going to try to make them work, they ended up being too big, but i just cut down the connectors I had.

[These AAA battery connectors](https://www.aliexpress.com/item/32748276632.html?spm=a2g0o.detail.1000060.1.43aa2bd5zQJZWe&gps-id=pcDetailBottomMoreThisSeller&scm=1007.13339.169870.0&scm_id=1007.13339.169870.0&scm-url=1007.13339.169870.0&pvid=18fe1964-22dc-4181-bf45-9f15c9984972&_t=gps-id:pcDetailBottomMoreThisSeller,scm-url:1007.13339.169870.0,pvid:18fe1964-22dc-4181-bf45-9f15c9984972,tpp_buckets:668%230%23131923%2344_668%230%23131923%2344_668%23888%233325%2312_668%23888%233325%2312_668%232846%238107%231934_668%235811%2327183%2360_668%236421%2330827%23654_668%232717%237563%23531_668%231000022185%231000066058%230_668%233468%2315614%23560_668%232846%238107%231934_668%235811%2327183%2360_668%236421%2330827%23654_668%232717%237563%23531_668%233164%239976%23912_668%233468%2315614%23560&&pdp_ext_f=%7B%22scene%22:%223339%22%7D) might be more appropriate 



## Wires

I used [this silicone cover](https://www.adafruit.com/product/3164) 30 AWG wire from adafruit, in every colour they have, top make the wiring easier to read. they have [shorter lenghts](https://www.adafruit.com/product/2005) too

## Screws

I used M2x6 throughout the camera, with three M1.6 screws for the lens, and one for the shutter. Mostly countersunk, some flatheads.


## Stock Material

Aside from 3d printed PLA, which I primed sanded and painted, I used [6082 2mm alumium stock](https://www.ebay.com/itm/112740193864?var=413237586241), 6082 because finding 6061 stock in Europe for a reasonable price was quite difficult. 

# Main PCB Components

I mill the pcb out of [dual sided PCB boards](https://www.aliexpress.com/item/32982995169.html?spm=a2g0s.9042311.0.0.55f94c4dG0YZZr)

The camera runs primarily off of an [Arduino Nano Every](https://store.arduino.cc/arduino-nano-every), with a [MAX14870 Single Brushed DC Motor Driver Carrier](https://www.pololu.com/product/2961) to drive the motors. Using the 4 14250 batteries the camera operates at 14-16V. 

The shutter circuit has a 2N2222 Transistor acting like a switch, and a 1k Ohm base resistor.
There's also a 100uF capacitor across the power supply to reduce noise.

A pdf of the schematic is [here](https://github.com/Panomicron/Chromium/blob/main/Chromium/Hardware/Electrical/Schematic%20v28.pdf)

