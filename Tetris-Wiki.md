## Project Description
        <p>This project is a recreation of the classic 1985 video game Tetris that runs on the De1-SoC board and consists of nine Verilog modules. In this game, the player uses the buttons on the board to move and/or rotate a falling tetromino before it lands on the ground. Tetrominoes continue to spawn and fall until they have reached the top of the game board. The player can fill rows with placed tetrominoes in order to clear the board, score more points, and reach a higher level, which will in turn increase the falling speed of the tetrominoes.</p>
## Module Overview
### tetris.v:
	<p>This is the main top-level module where the finite state machine is located. There are a total of twenty-eight states the program can go through. When the game is loaded, the program begins in a START state and then directly proceeds to a DROP_BLOCK state. In this state, if the current block has not landed, an enable variable called do_drop_block will remain on, activating the game_controller.v module. Otherwise, the block’s coordinates will be saved in a 200-bit variable that determines which of the board’s 200 blocks are occupied, and do_drop_block is disabled. The program will then proceed through a series of states that determine if rows need to be cleared and, if so, clears them and shifts the rows above it down. It does this by checking if all available spaces in each row are filled by looping over them and counting them. If the program counts to ten, meaning all available spaces are filled, the program will shift the rest of the board down by, for every row above the current row, cloning the above row into the current row. At this point, the program loops over the current row again to determine if the row needs to be cleared again after being cloned. Once the clearing and shifting is complete, the program will adjust the player’s score based on the number of rows cleared, their level based on the current score, and increase the speed based on the current level. The game will finally check if the game is over by determining whether the game_over variable, which is set in the game_controller module, is equal to 1. If so, the game is over. Otherwise, do_drop_block is set to 1 and the game returns to the DROP_BLOCK state.</p>

### pattern_generator.v:
	<p>This module is responsible for drawing the game to the VGA. It begins by checking if the current block has landed. If it has, it will set a variable called is_block_selected to 0, indicating a new block needs to be generated. If this is the case, and the game is not over, a variable called random_en will be enabled and then immediately disabled to “catch” a pseudo-random value from 0-6 in the random.v module. This value is input into the block_selector.v module to select a tetromino based on the random value obtained, and the module will output the block’s color and dimensions. The program also detects if and how many times KEY[2] has been pressed in order to rotate the block accordingly, assuming it fits inside the board’s boundaries. Finally, the module passes through each pixel and determines what color it needs to be. It passes through an if-else statement to determine if the pixel is part of the current block, previously placed blocks, or the game board and outputs the appropriate color to the top level module to be input into the vga_controller module.</p>

### game_controller.v:
	<p>This module accepts the player’s inputs on the board and moves the active tetromino accordingly. The module will only be active if do_drop_block is enabled. If so, it will actively wait for a button input from the player. If the player presses the button to move the block to the right or left, the program will check moving the block right would place the block outside the board’s boundaries or cause the block to overlap with an already placed block. If neither of these scenarios occur, the block will move accordingly. The block will then proceed to move down at an interval determined in the top-level module. If the player enables SW[0], the block will move eight times as fast in order to speed up the game.</p>

### block_selector.v:
	<p>This module contains all of the information for each tetromino including its dimensions and color. Based on the input values of block_type and rotate_en from the pattern_generator.v module, it will output the according color, dimensions, and orientation of the selected block.</p>

### vga_controller.v:
	<p>This module is adapted from a similar vga_controller module from Project F’s tutorial on FPGA graphics (https://projectf.io/posts/fpga-graphics/).</p>

### edge_detector.v:
	<p>This module is used to convert an individual button press into a pulse that is immediately enabled and then disabled. This is so that when the player presses the button to move the active block left or right, it moves only one space rather than moving all the way to the left/right border. When the button is pressed, two values sync1 and last_state are set to 0. The output value is set to the XOR of the two values, meaning in this case, it is equal to 0. After 1 clock cycle, sync1 is set to 1, causing the output value to become one for a brief moment until the next clock cycle when last_state is set to 1, causing the output value to become 0 again until the button is pressed again.</p>

### random.v:
	<p>This module serves as an LFSR to generate a pseudo-random value from 0-6. Since an LFSR can not generate the value 0, the program generates a pseudo-random value from 1-7 by starting with a 3-bit seed number (1 in the case of this program), shifting the two rightmost values of the seed to the front, and setting the new least significant bit to the XOR output of the previous value’s two most significant bits. Then, the value is subtracted by one to create a number from 0-6 and is then output.</p>

### seven_segment.v:
	<p>This module converts an inputted single digit decimal value into a binary value that is then output to the appropriate seven-segment display. If the number 10 is input, it outputs a  single dashed line to the display to signify the game is over.</p>

### six_decimal_vals.v:
	<p>This module takes the decimal values for the current score and level and isolates each digit place to be uploaded to an individual seven-segment display. When the game is over, it updates the level displays to show dashed lines rather than the current level.</p>
## Project Demo
<p>https://youtube.com/shorts/ogsWguntYys?feature=share</p>
## Future Improvements
<p>Although the project recreates the most important mechanics of Tetris, a few additional features could be implemented in the future to improve the overall gameplay experience.
Potential improvements include:
* Adding a preview of the next tetromino.
* Adding a feature that allows the player to hold a tetromino for later use.
* Improving rotation and collision detection near the edges of the game board.
* Adding sound effects when tetrominoes land or rows are cleared.
* Displaying the player's score and level directly on the VGA monitor.
* Implementing a high-score system.
* Adding a start menu.</p>
## Conclusion
<p>Our game is an FPGA adaptation of the classic 1985 video game Tetris implemented with nine Verilog modules. The player moves and rotates falling tetrominoes until they land, attempting to clear the board and score points by completing rows of tetrominoes.</p>
## References
<p>VGA tutorial and code: https://projectf.io/posts/fpga-graphics/</p>