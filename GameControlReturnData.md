

<h2 id="game_control_return_data">Game Control Return Data</h2>

This is the package that needs to be send by the robot to show up in the Game Controller.<br><br>

<table border="1" width="100%">
    <tr>
        <th>Number of Bytes/<br>Occurrences</th>
        <th>Identifier</th>
        <th>Explanation</th>
    </tr>

    <tr class="bytes">
        <td>4</td>
        <td>header</td>
        <td>The header flag for the package. In this case = 'RGrt'.</td>
    </tr>

    <tr class="byte">
        <td>1</td>
        <td>version</td>
        <td>The version of the return protocol. Currently version 2.
        </td>
    </tr>
    <tr class="byte">
        <td>1</td>
        <td>team</td>
        <td>The unique team number of the player</td>
    </tr>

    <tr class="byte">
        <td>1</td>
        <td>player</td>
        <td>The unique player number of the player</td>
    </tr>
    <tr class="byte">
        <td>1</td>
        <td>message</td>
        <td>What the player can say. <br>
            See <span class="java">@data.values.PlayerResponses</span> for allowed values.
        </td>
    </tr>
</table>