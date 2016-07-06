#RhinoTools Docs:

### Installation:
With each file comes installation instructions.
As a general rule of thumb:
* All python files are installed by copying to the Rhino script folder. ie.: C:\Users\"USER"\AppData\Roaming\McNeel\Rhinoceros\5.0\scripts

Options to use the function:
* Recommended: Import the bundled "Block Tools.rui" toolbar with readymade buttons to call the functions (found in the ui folder).
* Add a new button with the following macro: ( _NoEcho !-_RunPythonScript "MakeUnique.py" _Echo )
* Add an alias with the above command
* Call the script directly by using this command: "-RunPythonScript MakeUnique.py"


### Use:
#####ResetBlockScale:
*Select one or more blocks that has been scaled.
*Run the "ResetBlocksScale" script as described in the installation guide.
*The blocks are reset to initial scale while keeping rotation.

#####MakeUnique:
*Select one or more blocks of a given definition.
*Run the "MakeUnique" script as described in the installation guide.
*All selected blocks of same definition will be replaced by a new block with a new definition. The ne block definition will have "#n" added to its name. Ie.: "WindowBlock#1","WindowBlock#2"..."WindowBlock#n".

#####SelectSameBlocks:
*Select one or more blocks of which types you want to select.
*Run the "SelectSameBlocks" script as described in the installation guide.
*All blocks of same definitions will be selected.