<h3>General Notes</h3>

This explains the GameController protocol. If there is an reference to a Java Class
it is referenced as @package.ClassName which can be used to check the allowed values for this field.
You will find the byte values for the referred classes in the [Data Values](DataValues.md).

The game controller send out packages on the GAMECONTROLLER_DATA_PORT=3838 and expects the
response from players who are connected to the GameController on the GAMECONTROLLER_RETURN_PORT=3939.<br><br>

You will need to interpret a package [GameControlData](GameControlData) and respond
with a package [GameControlReturnData](GameControlReturnData.md). The Byte order is LITTLE_ENDIAN. 

Other Structures that you encounter in the Protocol are the 
  * [TeamInfo](TeamInfo)
  * [PlayerInfo](PlayerInfo)
  * [SecondaryStateInfo](SecondaryStateInfo)
 
Current Protocol Definitions can be found:
 * [C++](https://github.com/RoboCup-Humanoid-TC/GameController/tree/master/include)
 * [Python](https://github.com/RoboCup-Humanoid-TC/GameController/tree/master/protocols/python)