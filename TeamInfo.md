| C-Type        | Bytes | Identifier                            | Explanation  |
| ------------- | ----- | ------------------------------------- |:------------:|
| uint8_t       | 1     | teamNumber                            | The unique number of the team |
| uint8_t       | 1     | teamColour                            | The type of the game that is played.<br>See [@data.values.TeamColors](https://github.com/RoboCup-Humanoid-TC/GameController/blob/master/src/data/values/TeamColors.java) for allowed values |
| uint8_t       | 1     | score                                 | The team's score
| uint8_t       | 1     | penaltyShot                           | The penalty shot counter
| uint16_t      | 2     | singleShots                           | The bits represent penalty shot success
| uint8_t       | 1     | coachSequence                         | sequence number of the coach's message
| byte[253]     | 253   | coachMessage[SPL_COACH_MESSAGE_SIZE]  | The coach's message to the team<br><br>See [@data.spl.SPLCoachMessage](https://github.com/RoboCup-Humanoid-TC/GameController/blob/master/src/data/spl/SPLCoachMessage.java) for more information |
| RobotInfo     | -     | coach                                 | the coach's message to the team
| RobotInfo[11] | -     | players[MAX_NUM_PLAYERS]; // the team's players | the coach's message to the team

The size of the player info of RobotInfo depends on the MAX_NUM_PLAYERS
and the SPL_COACH_MESSAGE_SIZE which currently have the respective values visible above.


    
    TODO - Adapt protocol such that it is interpretable easily without prior knowledge:
    
    -> Add field - coachMessageLength -in the protocol that determines how long the coach message is.
    -> Add field that explains how many robots the player has
    -> Add field that flags  true/false wether the first one of those robots is the coach or not
    (that would allow to reduce the package size for the HL massively as we can specify zero)