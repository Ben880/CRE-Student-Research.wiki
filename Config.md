# Config files
## cfg.json
within this file the reference to participant and user are the same person.
found in cfg.json
(updated 1/29/2021)
* projectName: name that shows up on the window and output files
* assetDir: directory for assets
* dir_assets: new name for assetDir to fit formatting, directory for assets
* dir_sound: directory for sound stim folder
* dir_music:  each index in array contains a music type that corelates to a path from the sound stim directory. Default "dir_music": ["None", "Relax", "Stress"],
* devMode: 1=True 2=False, if dev mode is on pressing space will advance practice phases until the keys 'u' or 'i' are pressed
* skip_*: skips a phase
* trial_*: variables and strings for trial phase
* training_*: variables and strings for training phase
* practice_*: variables and strings for practice phase
* sm_*: variables and strings for state machine
* exit_*: variables and strings for exit phase
* trainingMoves: random amount of move to use for training section of experiment ([1, 4])
* trainingTrials: amount of rounds to run in  training before 'requirement' runs (40)
* trainingRequirementSize: number of runs for participant to do after training Trials. (10)
* trainingRequirementCorrect: number of runs required for user to get correct within the amount of trainingRequirementSize (9/10 correct)
* winRes: components use pixels for display and should be  calculated by resolution multiplied by a percentage. This value should be set to the resolution of the monitor.
* state_moves: reminders/hints of the amount of points the user gets for each move.
* instructions_text: text to be displayed on instructions portion. Program will automatically end instructions segment after the last string in the array has been displayed.
* continue_text: default continue text for continue text display
* practice_text: text shown during practice. Existing text can be edited freely to correct for wrapping and grammar. Adding lines of text without modifying program will cause the text to not show at the proper time. This config option mainly exists to edit grammar and to ease translation to other languages. (to add portions code needs to be changed in Phases.py)
* practice_key_requirement: amount of time u and i must be pressed in order to move past phases 4 5 and 6 (rememberUI, rememberU, rememberI)
* practice_target_2m: definitions for state machine in practicing getting to a target in 2 moves during  practice section.
* practice_target_1m: definitions for state machine in practicing getting to a target in 1 moves during practice section.
* practice_display_last: during these practice phases the program will append the score of the last move.
* practice_key_requirement2: amount of times the u and i keys must be pressed to pass the memory section of the practice.
* points_requirement: amount of points required to continue to the next section of practice. 
* successful_2moves: how many times the user must score >= 0 in this phase to continue. Phase gives two moves for user to use.
* successful_timed: how many times the user must score >= 0 in this phase to continue. Phase gives two moves for user to use with 9s thinking time and 2.5 s moving time.
* think_timer: how long user has to think during timed practice phase.
* move_timer: how long the user has to move after first move or think timer has expired during practice phase.
* practice_timer: how long the user must move around for during timed(3) phase of practice 
## colors.json
contains all of the colors used in the experiment display.
## positions.json
positions and sizes of all elements used in experiment 