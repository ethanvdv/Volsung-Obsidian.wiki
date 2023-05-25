• Outline of steps taken to ensure that the project
firmware and hardware can be (re) configured for
additional features.

# Configuration of Firmware and Hardware

The firmware was created with additional devices in mind. Each Thingy is flashed with the same firmware, but given a unique name to make the process of data collection easier.

As the BLE data is sent using advertising data, there is no need to manage multiple connections which would have complicated the onboarding process for adding on new devices.

The training method is designed such that adding on new exercises is easy. Data can be appended onto an existing dataset, or separated into an individual dataset. TrainData.py prompts the user for an input to allow for any new exercises to be created. 


• Outline of steps taken to ensure that the project can be
deployed in the field by non-project members.

# Deployment by Non-Project Members

The project has a low barrier to entry. It was designed such that the existing dataset will transferable between people with reasonable results. This essentially allows for "plug and play" where if the Thingys are placed in the correct spots on the person, then no training needs to be done and a reasonable classification can be made.

Of course the prediction will be more accurate when trained on the individual. The TrainData.py outputs to a csv which can then be copied directly into an existing dataset, or used as a new dataset. 

The only important thing to note when setting up, is that the orientation of both Thingy52s matter significantly. 

Our data was trained with:

The device with the Bluetooth name "Thingy", is placed in the right hand pant pocket of the user. The red flashing light should face away from you, and in the top left hand corner from the perspective of the user. 

The second devices with Bluetooth name "Thingy_1" is placed in an active band on the upper left arm of the user. The red flashing light faced outwards, positioned in the top right hand corner from the perspective of the user.
