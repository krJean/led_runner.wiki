# Cabinet
![Technical Drawing of IKEA Havsta Storage Combination w/ Glass Doors](https://www.ikea.com/us/en/images/products/havsta-storage-combination-w-glass-doors-white__0765682_pe753624_s5.jpg?f=xs)

Only the upper cabinet of each cabinet stack will be lit (lower cabinets do not have glass doors).
There are two cabinet stacks (as pictured) and each upper cabinet will be lit.

Not shown are three shelf inserts in the upper half of the cabinet behind the glass doors. This creates four shelves available to put items on (3 shelves plus the bottom face of the upper half up the cabinet) and to put LEDs under (3 shelves plus the top face).

- Total upper cabinets: 2
- Total shelves: 8
- Interior shelf width: 76 cm

# Electronics

Counting the top face as a "shelf", the LED strips will run the width of each shelf and will be positioned towards the front and underneath.
Each strip will have its own microcontroller positioned on the perpendicular vertical wall either on the left or right (this is yet to be decided, but will probably be mirrored on either cabinet).
This ensures that the data cable connected directly to the LEDs is as short as possible.
The wires from the FPGA to the microcontrollers will run vertically along the outside back of the cabinet and enter the inside back just under each shelf.
The back face is made of paper board so creating a hole to deliver the wires will be trivial.

# LED Strip Casing
The LED strip casing will be made from clear raw PLA printed on a Creality Ender3 3D printer.
This will house the LED strip, secure the strip to the shelf, and diffuse its light.
The casing cross section will be a right triangle such that the LEDS are facing ~45 degrees into the cabinet to direct light inwards and not just straight down.