Knights are your heavy hitters. They aren't really suited for unskilled labor, but they can defend themselves pretty good.

# Abilities

## walk()

<table>
  <tr>
    <td>
      <img src="https://by-royal-decree.vercel.app/images/documentation/knight/walk.png" alt="" style="width:100px;">
    </td>
    <td>
      <table>
        <tr>
          <th>Instant Action</th>
          <td>No!</td>
        </tr>
        <tr>
          <th>Params</th>
          <td>"left" | "right" | "up" | "down"</td>
        </tr>
        <tr>
          <th>Return Type</th>
          <td>void</td>
        </tr>
      </table>
    </td>
  </tr>
</table>

**walk()** is the basic means of movement for all of your player-controllable entities. It moves you to the next grid position you specified.  
**Attention!** walk() takes time to finish. Make sure to "await" it before you queue up more commands! 

<table>
  <tr>
    <td>
      <img src="https://by-royal-decree.vercel.app/images/documentation/knight/drown.png" alt="" style="width:100px;">
    </td>
    <td>
      Be careful of where you walk. Your knights can't swim!
    </td>
  </tr>
</table>

## feel()

<table>
  <tr>
    <td>
      <img src="https://by-royal-decree.vercel.app/images/documentation/knight/base_entity.png" alt="" style="width:100px;">
    </td>
    <td>
      <table>
        <tr>
          <th>Instant Action</th>
          <td>Yes</td>
        </tr>
        <tr>
          <th>Params</th>
          <td>"left" | "right" | "up" | "down" | void</td>
        </tr>
        <tr>
          <th>Return Type</th>
          <td>FeelData</td>
        </tr>
      </table>
    </td>
  </tr>
</table>