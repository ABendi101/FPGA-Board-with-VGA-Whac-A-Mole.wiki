The detailed rundown

The game runs off of the wam_main.v module which calls out the many different modules to complete tasks for it. Since this game runs on a 50MHz clock, the game is constantly instantiating these other modules so they update the display almost instantaneously. I will explain how the game it'self works and then Get into the display of the board and the VGA.

When it boots up the first condition checked is to see whether or not the "clr" button is on. If you aren't holding down the far right button it will read clr as being equal to 1 because it's active high so when you press the button, the clr will go down to zero and the game will begin. 

The first module to dive into is the wam_hrdn.v module. Within this module we have wam_hrdn() and wam_par(). wam_hrdn() reads what level of difficulty the game is set to. This then sends information back to wam_main.v about how hard the game is. 

The wam_gen.v module then takes in the hardness level of the game. In this module we have wam_gen() and wam_rdn(). wam_rdn() creates a random number 0-7 to decide which hole a mole will appear in. wam_gen() calls out to the wam_par() module within wam_hrdn.v and assigns values to the age of the mole by using the hardness level we discussed. Then wam_gen() uses all this information to generate the moles. It does this constantly as well. 

We then have a wam_hit.v fild with 2 modules within; wam_tap() and wam_hit(). wam_taap() is constantly read the switches to see which ones are turned on. It then send this information to wam_hit(). wam_hit() then checks whether or not there was in fact a mole at the switch that was turned on. If there was it will send a positive hit result if not it wont. It sends this information back to wam_main.v. 

Then information is sent on into wam_scr.v. This File contains wam_scr() and wam_cnt(). wam_scr() receives a positive hit signal and adds to the score and returns it to wam_main.v. wam_cnt() is there incase you wanted to enlarge the scoring capabilities of the design however for our purpose we kept it by 1's and only needed 2 seven segment decoders.

While all this is going on, the wam_dis.v is displaying on the FPGA board. It takes in the "score" register. Within wam_dis.v we have wam_dis(), wam_led(), and wam_lst(). wam_main.v calls on wam_led() directly and sends it the "holes" register telling you what moles are up and which ones aren't. wam_led() then turns the led's on above the switches where there is a mole. wam_lst() is also called straight from the main module and tells it the difficulty level. All this info is sent into wam_dis() where is uses the seven segment decoders to display the score and difficulty. The seven segment decoder files are instantiated within wam_dis(). 

Onto the interesting part, VGA Display:

