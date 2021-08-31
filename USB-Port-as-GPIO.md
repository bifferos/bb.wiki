One of the limitations of the Bifferboard case is that it has few exits.  One of these is the USB port.  While playing around with some stripboard I noticed that even though the USB connector contacts are not exactly 0.1 inch pitch you can easily align stripboard such that it connects to them.

![](https://raw.githubusercontent.com/bifferos/bb/master/projects/usb_mod/usb1.jpg)

Similar, but not exactly the same as some low profile USB storage sticks.  The trouble is, I have many simple projects needing GPIO, but don't always want to go via a USB->GPIO converter.  There's no point in having the extra cost or complexity.  One example is a doorbell that generates a UDP packet.  You could use a USB->Serial converter and sample one of the modem control lines to pick up a contact closing, but it just adds work both in the wiring and the software.

So I took a look at where the USB data lines go, and it seems they go from the IO board direct to the CPU board, and no other components are involved on the IO board.  If the pins on the CPU board are cut, the USB connector is then free to be used for two digital IO lines to exit the enclosure.

![](https://raw.githubusercontent.com/bifferos/bb/master/projects/usb_mod/usb2.jpg)

One of the lines can be connected to the push-switch IO pin.  This is what I decided to use for my doorbell because it means pushing the button has the same effect as ringing the bell.

![](https://raw.githubusercontent.com/bifferos/bb/master/projects/usb_mod/usb3.jpg)

After this mod, it's simply a matter of cutting and then carefully filing down some stripboard so it sits in the right place.  There are different thicknesses of stripboard, the 1.6mm stuff works very well, but if you have thinner stripboard, you can bend the two lower springs on the USB socket shell up so the board is a tighter fit and that also seems to hold reasonably firmly.

![](https://raw.githubusercontent.com/bifferos/bb/master/projects/usb_mod/usb4.jpg)

![](https://raw.githubusercontent.com/bifferos/bb/master/projects/usb_mod/usb5.jpg)

Of course, if you do have practically any broken USB device with an 'A' connector and a lead on it you could hack it off and use that instead, when I did this project there was nothing to hand because I'd recently had a clear-out of broken stuff (the recycling collectors now take home electronics).  The two yellow wires go direct to my doorbell.

![](https://raw.githubusercontent.com/bifferos/bb/master/projects/usb_mod/usb6.jpg)

The full rootfs (which can easily be placed on a 1MB flash device if you have one) can be found [here.](https://github.com/bifferos/bb/tree/master/tiny/files/doorbell).

The main [daemon script](https://github.com/bifferos/bb/blob/master/tiny/files/doorbell/service.sh) will send UDP packets at 10mS intervals so long as the button is pressed, and will sample the button at 1mS intervals to make sure it catches the press.

