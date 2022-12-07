The detailed rundown

The game runs off of the wam_main.v module which calls out the many different modules to complete tasks for it. Since this game runs on a 50MHz clock, the game is constantly instantiating these other modules so they update the display almost instantaneously. I will explain how the game it'self works and then Get into the display of the board and the VGA.

When it boots up the first condition checked is to see whether or not the "clr" button is on. If you aren't holding down the far right button it will read clr as being equal to 1 because it's active high so when you press the button, the clr will go down to zero and the game will begin. 

The first module to dive into is the wam_hrdn.v module. Within this module we have wam_hrdn() and wam_par(). wam_hrdn() reads what level of difficulty the game is set to. This then sends information back to wam_main.v about how hard the game is. 

The wam_gen.v module then takes in the hardness level of the game. In this module we have wam_gen() and wam_rdn(). wam_rdn() creates a random number 0-7 to decide which hole a mole will appear in. wam_gen() calls out to the wam_par() module within wam_hrdn.v and assigns values to the age of the mole by using the hardness level we discussed. Then wam_gen() uses all this information to generate the moles. It does this constantly as well. 

We then have a wam_hit.v fild with 2 modules within; wam_tap() and wam_hit(). wam_taap() is constantly read the switches to see which ones are turned on. It then send this information to wam_hit(). wam_hit() then checks whether or not there was in fact a mole at the switch that was turned on. If there was it will send a positive hit result if not it wont. It sends this information back to wam_main.v. 

Then information is sent on into wam_scr.v. This File contains wam_scr() and wam_cnt(). wam_scr() receives a positive hit signal and adds to the score and returns it to wam_main.v. wam_cnt() is there incase you wanted to enlarge the scoring capabilities of the design however for our purpose we kept it by 1's and only needed 2 seven segment decoders.

While all this is going on, the wam_dis.v is displaying on the FPGA board. It takes in the "score" register. Within wam_dis.v we have wam_dis(), wam_led(), and wam_lst(). wam_main.v calls on wam_led() directly and sends it the "holes" register telling you what moles are up and which ones aren't. wam_led() then turns the led's on above the switches where there is a mole. wam_lst() is also called straight from the main module and tells it the difficulty level. All this info is sent into wam_dis() where is uses the seven segment decoders to display the score and difficulty. The seven segment decoder files are instantiated within wam_dis(). 




Onto the interesting part, VGA Display:
The projectVGA.v file works as a home base module for the rest of the VGA modules. vga_adapter.v, vga_adress_translater.v, vga_controller.v, and vga_pll.v were part of one big zip file credited to Chris Lallo and all the following information about the files was written in the files already.

vga_adapter.v: This is an implementation of a VGA Adapter. The adapter uses VGA mode signalling to initiate
a 640x480 resolution mode on a computer monitor, with a refresh rate of approximately 60Hz. It is designed for easy use in an early digital logic design course to facilitate student projects on the Altera DE2 Educational board. This implementation of the VGA adapter can display images of varying colour depth at a resolution of 320x240 or 160x120 superpixels. The concept of superpixels is introduced to reduce the amount of on-chip memory used by the adapter. The following table shows the number of bits of on-chip memory used by the adapter in various resolutions and colour depths.

vga_adress_translator.v: This module converts a user specified coordinates into a memory address. The output of the module depends on the resolution set by the user. Set this parameter to "160x120" or "320x240". It will cause the VGA adapter to draw each dot on the screen by using a block of 4x4 pixels ("160x120" resolution) or 2x2 pixels ("320x240" resolution). It effectively reduces the screen resolution to an integer fraction of 640x480. It was necessary to reduce the resolution for the Video Memory to fit within the on-chip memory limits.

vga_controller.v: Go through each line of the screen and read the colour each pixel on that line should have from the Video memory. To do that for each (x,y) pixel on the screen convert (x,y) coordinate to a memory_address at which the pixel colour is stored in Video memory. Once the pixel colour is read from video memory its brightness is first increased before it is forwarded to the VGA DAC.

vga_pll.v: This module is what facilitates the communication between the monitor and the board by using the clocks and such.





As for what you see when playing:
All you have to worry about when editing the visuals of the game, is the projectVGA.v file and the visaul.v file.



