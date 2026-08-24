The _HCJE_ provides support for animated sprites based on image frames. To use them, the first thing you need is a texture image and its associated data file. The texture image is an image containing a number of frames

<table>
<tr><td>Sprite 0<br>Frame 0</td><td>Sprite 0<br>Frame 1</td><td>Sprite 0<br>Frame 2</td></tr> 
<tr><td>Sprite 0<br>Frame 0</td><td>Sprite 0<br>Frame 1</td><td>Sprite 0<br>Frame 2</td></tr> 
<tr><td>Sprite 0<br>Frame 0</td><td>Sprite 0<br>Frame 1</td><td>Sprite 0<br>Frame 2</td></tr> 
</table>

The data file is a JSON encoded file containing an object with a single `frames` property. The value of the `frames` property's is an object containing multiple properties. The name of each property is a unique string key identifying the image associated with the property. The value of the property is an object named `frame` containing the following numeric properties:

All values are pixels:

* x: the position in the texture of the left of the frame.
* y: the position in the texture of the top of the frame.
* w: the width of the frame.
* h: the height of the the frame.

The following is an example JSON file:

```json
{
  "frames": {
     "image0.png": {
	"frame": {"x":1,"y":1,"w":48,"h":48}
      },
      "image1.png": {
	"frame": {"x":51,"y":1,"w":48,"h":48}
      }
  }   
}
```



> [!NOTE]
> The busy indicator displays an hour glass on screen while the image loads. See [TimeLimitedBusyIndicator](https://henspace.github.io/html-css-js-engine/jsdoc/engine/module-hcje_domTools.TimeLimitedBusyIndicator.html) for more details.