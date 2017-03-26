### GameControlReturnData

This is the package that needs to be send by the robot to appear in the Game Controller.

| C-Type      | Bytes | Identifier           | Explanation  |
| ----------- | ----- | -------------------- |:--------------------:|
| char[4]     | 4     | Header               | A String that is considered the Header 'RGrt' |
| uint8_t     | 1     | Protocol Version     | Identifying the Version of the Protocol |
| uint8_t     | 1     | team                 | The unique team number of the player |
| uint8_t     | 1     | player               | The unique player number of the player |
| uint8_t     | 1     | message              | The message that the player says. <br>See [@data.values.PlayerResponses](https://github.com/RoboCup-Humanoid-TC/GameController/blob/master/src/data/values/PlayerResponses.java) for allowed values |