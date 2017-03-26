<h3>General Notes</h3>

This explains the GameController protocol. There can be references to Java Enums 
which list the allowed values for the respective field. You can find them also in the [Data Values](DataValues.md).

The game controller send out packages on the GAMECONTROLLER_DATA_PORT=3838 and expects the
response from players who are connected to the GameController on the GAMECONTROLLER_RETURN_PORT=3939.<br><br>

You will need to interpret a package [GameControlData](GameControlData) and respond
with a package [GameControlReturnData](GameControlReturnData.md). The Byte order is LITTLE_ENDIAN. 

Other Structures that you encounter in the Protocol are the 
  * [TeamInfo](TeamInfo)
  * [RobotInfo](RobotInfo)
  * [SecondaryStateInfo](SecondaryStateInfo)
 
Current Protocol Definitions can be found:
 * [C++](https://github.com/RoboCup-Humanoid-TC/GameController/tree/master/include)
 * [Python](https://github.com/RoboCup-Humanoid-TC/GameController/tree/master/protocols/python)