
# Controllable Entities

Currently, the system lets you control two different groups of entities separately: **Pawns** or **Knights**.  
All members of one group share the same "brain" so their logic needs to be built universal enough to satisfy the level objective for each instance of that group.

## Pawns

### Motivation
Pawns are your standard footfolk. They are able to gather resources, set up buildings and basic tasks like that, but they are fully defenseless.

### Abilities

#### walk()

<table>
  <tr>
    <td>
      <img src="https://by-royal-decree.vercel.app/images/documentation/pawn/walk.png" alt="" style="width:100px;">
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
      <img src="https://by-royal-decree.vercel.app/images/documentation/pawn/drown.png" alt="" style="width:100px;">
    </td>
    <td>
      Be careful of where you walk. Your pawns can't swim!
    </td>
  </tr>
</table>

#### feel()

<table>
  <tr>
    <td>
      <img src="https://by-royal-decree.vercel.app/images/documentation/pawn/base_entity.png" alt="" style="width:100px;">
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

**feel()** lets you get a sense of your surroundings. You can sense the tile you are standing on right now by calling it without param.
It returns an Object of type "FeelData" which includes information about the tile specified.

#### pickUp()

<table>
  <tr>
    <td>
      <img src="https://by-royal-decree.vercel.app/images/documentation/pawn/pickUp.png" alt="" style="width:100px;">
    </td>
    <td>
      <table>
        <tr>
          <th>Instant Action</th>
          <td>Yes</td>
        </tr>
        <tr>
          <th>Params</th>
          <td>void</td>
        </tr>
        <tr>
          <th>Return Type</th>
          <td>void</td>
        </tr>
      </table>
    </td>
  </tr>
</table>

**pickUp()** lets you pick up a resource you are directly standing on. You can only hold one at a time.

#### drop()

<table>
  <tr>
    <td>
      <img src="https://by-royal-decree.vercel.app/images/documentation/pawn/drop.png" alt="" style="width:100px;">
    </td>
    <td>
      <table>
        <tr>
          <th>Instant Action</th>
          <td>Yes</td>
        </tr>
        <tr>
          <th>Params</th>
          <td>void</td>
        </tr>
        <tr>
          <th>Return Type</th>
          <td>void</td>
        </tr>
      </table>
    </td>
  </tr>
</table>

**drop()** drops the resource you are holding onto the tile you are standing on right now.

## Knights

### Motivation
Knights are your heavy hitters. They aren't really suited for unskilled labor, but they can defend themselves pretty good.

### Abilities

#### walk()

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

#### feel()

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