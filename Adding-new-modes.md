List of things to be done inorder to add in a new mode
1) Create a file with the following
   * A non-static function for creating the Mode struct for the mode
   * A function that handles the key presses for the command 
   * A free function that is placed within said Mode struct to free it //May be removed

2) Go to the ModeRounting file and do the following
   * increment the modeCount by 1
   * add in a new case to the bottom of the getModeFromSelection() that follows the pattern of the other existing modes