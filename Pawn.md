# Motivation

Pawns are your standard footfolk. They are able to gather resources, set up buildings and basic tasks like that, but they are fully defenseless.

# User-Relevant Getters

There is _plenty_ of more getters that can be used for level validation, but they very certainly not relevant in game, so they are not listed here.

| Name               | Type                  | Comment                                   |
| ------------------ | --------------------- | ----------------------------------------- |
| x                  | number                | Position on the Grid                      |
| y                  | number                | Position on the Grid                      |
| name               | "pawn"                |                                           |
| color              | string                | Hex Color including pound sign, "#------" |
| isDrowning         | boolean               | Is the pawn currently in water?           |
| isFinished         | boolean               | Has the pawn already ended their routine? |
| isHoldingRessource | boolean               | Does it hold a resource currently         |
| heldResource       | [Ressource](https://github.com/MilanFox/By-Royal-Decree/wiki/Ressource) \| undefined | Links to the Ressource it is holding      |

# User-Relevant Methods

There is _plenty_ of more methods that are used for sprite rendering, etc., but they very certainly not relevant in game, so they are not listed here.

## walk()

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

## feel()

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
          <td><a href="https://github.com/MilanFox/By-Royal-Decree/wiki/Other-Types#feeldata">Feel Data</a></td>
        </tr>
      </table>
    </td>
  </tr>
</table>

**feel()** lets you get a sense of your surroundings. You can sense the tile you are standing on right now by calling it without param.
It returns an Object of type "FeelData" which includes information about the tile specified.

## pickUp()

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

## drop()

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