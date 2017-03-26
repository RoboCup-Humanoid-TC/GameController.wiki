| Number of Bytes/<br>Occurrences        | Identifier           | Explanation  |
| -------------------------------------- |:--------------------:| ------------ |
| 4     | Header | A String that is considered the Header 'RGme' |
| 1     | Protocol Version      |   Identifying the Version of the Protocol |
| 1     | packetNumber      |    text |
| 1     | playersPerTeam      |    The numbers of Players per Team |
| 1     | gameType      |    The type of the game that is played.<br>See <span style="color: blue">``` @data.values.GameTypes``` for allowed values |

 <tr>

    <tr class="byte">
        <td>1</td>
        <td>playersPerTeam</td>
        <td>The numbers of Players per Team</td>
    </tr>
    <tr class="byte">
        <td>1</td>
        <td>gameType</td>
        <td>
            The type of the game that is played.<br>
            See <span class="java">@data.values.GameTypes</span> for allowed values
        </td>
    </tr>
    <tr class="byte">
        <td>1</td>
        <td>state</td>
        <td>
            The state that the game is currently in.<br>
            See <span class="java">@data.values.GameStates</span> for allowed values
        </td>
    </tr>
    <tr class="byte">
        <td>1</td>
        <td>firstHalf</td>
        <td>Whether the game is in the first half (value=1) otherwise (value=0)</td>
    </tr>
    <tr class="byte">
        <td>1</td>
        <td>kickOffTeam</td>
        <td>The team number of the next team to kick off or DROPBALL</td>
    </tr>
    <tr class="byte">
        <td>1</td>
        <td>secondaryState</td>
        <td>
            The SecondaryState of the game.<br>
            See <span class="java">@data.values.SecondaryGameStates</span> for allowed values
        </td>
    </tr>
    <tr class="bytes">
        <td>4</td>
        <td>secondaryStateInfo</td>
        <td>The secondary state information giving information about the state.<br>
            See <a href="#secondary_state_info">below</a> or <span class="java">@data.states.SecondaryStateInfo</span> for allowed values.
        </td>
    </tr>

    <tr class="byte">
        <td>1</td>
        <td>dropInTeam</td>
        <td>number of team that caused last drop in</td>
    </tr>

    <tr class="byte">
        <td>1</td>
        <td>dropInTime</td>
        <td>number of seconds passed since the last drop in. -1 (0xffff) before first dropin</td>
    </tr>

    <tr class="byte">
        <td>1</td>
        <td>secsRemaining</td>
        <td>estimate of number of seconds remaining in the half</td>
    </tr>

    <tr class="byte">
        <td>1</td>
        <td>secondaryTime</td>
        <td>number of seconds shown as secondary time (remaining ready, until free ball, etc)</td>
    </tr>
    <tr class="struct">
        <td>2</td>
        <td>TeamInfo</td>
        <td>The information about both teams and their players</td>
    </tr>