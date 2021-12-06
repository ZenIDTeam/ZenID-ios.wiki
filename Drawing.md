# Drawing DSL

Commands are sent as a string in csv format with semi-colon (`;`) delimiters.
Each command starts by a command name, a number of parameters separated by semi-colons, and ends with a newline.

Undocumented parameters at the end of the line should be ignored.

#### Example
```
line;64;48;576;48;101;49;191;100;6
line;576;48;576;432;101;49;191;100;6
line;576;432;64;432;101;49;191;100;6
line;64;48;64;432;101;49;191;100;6
line;123;90;572;113;61;172;166;37;3
line;572;113;565;395;61;172;166;37;3
line;565;395;113;377;61;172;166;37;3
line;123;90;113;377;61;172;166;37;3
circle;383;263;12;150;0;0;11;-1
text;Reflections on text;320;48;center;center;255;255;255;170

```

All locations are in absolute coordinates where 0, 0 is the top-left.
Colors are in RGBA format, with unsigned bytes for channels (0-255). Alpha is the transparency. Alpha is not premultiplied.

Ticknesses are in pixels. A value of -1 means the shape should be filled, when relevant.

# Command List
## Line
<table>
  <tr>
    <th>0</th>
    <th>1</th>
    <th>2</th>
    <th>3</th>
    <th>4</th>
    <th>5</th>
    <th>6</th>
    <th>7</th>
    <th>8</th>
    <th>9</th>
  </tr>
  <tr>
    <td>"line"</td>
    <td>x1</td>
    <td>y1</td>
    <td>x2</td>
    <td>y2</td>
    <td>colorR</td>
    <td>colorG</td>
    <td>colorB</td>
    <td>colorA</td>
    <td>thickness</td>
  </tr>
  <tr>
    <td></td>
    <td colspan="2">Coordinates of line beginning</td>
    <td colspan="2">Coordinates of line end</td>
    <td colspan="4">Color</td>
    <td>Tickness of line in pixels</td>
  </tr>
  <tr>
    <td></td>
    <td>int32</td>
    <td>int32</td>
    <td>int32</td>
    <td>int32</td>
    <td>uint8</td>
    <td>uint8<br></td>
    <td>uint8</td>
    <td>uint8</td>
    <td>int32</td>
  </tr>
</table>

## Point
<table>
  <tr>
    <th>0</th>
    <th>1</th>
    <th>2</th>
    <th>3</th>
    <th>4</th>
    <th>5</th>
    <th>6</th>
    <th>7</th>
  </tr>
  <tr>
    <td>"point"</td>
    <td>x1</td>
    <td>y1</td>
    <td>colorR</td>
    <td>colorG</td>
    <td>colorB</td>
    <td>colorA</td>
    <td>size</td>
  </tr>
  <tr>
    <td></td>
    <td colspan="2">Coordinates of point</td>
    <td colspan="4">Color</td>
    <td>Size of point in pixels</td>
  </tr>
  <tr>
    <td></td>
    <td>int32</td>
    <td>int32</td>
    <td>uint8</td>
    <td>uint8<br></td>
    <td>uint8</td>
    <td>uint8</td>
    <td>int32</td>
  </tr>
</table>

## Text
If possible, draw text with an outline to increase contrast.
<table>
  <tr>
    <th>0</th>
    <th>1</th>
    <th>2</th>
    <th>3</th>
    <th>4</th>
    <th>5</th>
    <th>6</th>
    <th>7</th>
    <th>8</th>
    <th>9</th>
  </tr>
  <tr>
    <td>"text"</td>
    <td>text</td>
    <td>x</td>
    <td>y</td>
    <td>"left"|"right"|"center"</td>
    <td>"top"|"bottom"|"center"<br></td>
    <td>colorR</td>
    <td>colorG</td>
    <td>colorB</td>
    <td>colorA</td>
  </tr>
  <tr>
    <td></td>
    <td>Text to display</td>
    <td colspan="2">Location</td>
    <td>Horizontal alignment</td>
    <td>Vertical alignment</td>
    <td colspan="4">Text color</td>
  </tr>
  <tr>
    <td></td>
    <td>string</td>
    <td>int32</td>
    <td>int32</td>
    <td>string</td>
    <td>string</td>
    <td>uint8</td>
    <td>uint8</td>
    <td>uint8</td>
    <td>uint8<br></td>
  </tr>
</table>

#### Examples of alignment

The red cross is the text location.
<img width="374" alt="chrome_2019-07-03_14-19-09" src="https://user-images.githubusercontent.com/49084/60590994-aed2fd00-9d9d-11e9-8d2f-f3dd04c79890.png">

## Circle

<table>
  <tr>
    <th>0</th>
    <th>1</th>
    <th>2</th>
    <th>3</th>
    <th>4</th>
    <th>5</th>
    <th>6</th>
    <th>7</th>
    <th>8</th>
  </tr>
  <tr>
    <td>"circle"</td>
    <td>x1</td>
    <td>y1</td>
    <td>radius</td>
    <td>colorR</td>
    <td>colorG</td>
    <td>colorB</td>
    <td>colorA</td>
    <td>thickness</td>
  </tr>
  <tr>
    <td></td>
    <td colspan="2">Coordinates of center</td>
    <td>Radius of the circle</td>
    <td colspan="4">Color</td>
    <td>Border thickness in pixels or -1 for a filled circle</td>
  </tr>
  <tr>
    <td></td>
    <td>int32</td>
    <td>int32</td>
    <td>int32</td>
    <td>uint8</td>
    <td>uint8<br></td>
    <td>uint8</td>
    <td>uint8</td>
    <td>int32</td>
  </tr>
</table>

## Ellipse

<table>
  <tr>
    <th>0</th>
    <th>1</th>
    <th>2</th>
    <th>3</th>
    <th>4</th>
    <th>5</th>
    <th>6</th>
    <th>7</th>
    <th>8</th>
    <th>9</th>
    <th>10</th>
  </tr>
  <tr>
    <td>"ellipse"</td>
    <td>x1</td>
    <td>y1</td>
    <td>radiusX</td>
    <td>radiusY</td>
    <td>rotation</td>
    <td>colorR</td>
    <td>colorG</td>
    <td>colorB</td>
    <td>colorA</td>
    <td>thickness</td>
  </tr>
  <tr>
    <td></td>
    <td colspan="2">Coordinates of center</td>
    <td>Radius of the ellipse - axis X</td>
    <td>Radius of the ellipse - axis Y</td>
    <td>Rotation of the ellipse in radians</td>
    <td colspan="4">Color</td>
    <td>Border thickness in pixels or -1 for a filled circle</td>
  </tr>
  <tr>
    <td></td>
    <td>int32</td>
    <td>int32</td>
    <td>int32</td>
    <td>int32</td>
    <td>float</td>
    <td>uint8</td>
    <td>uint8<br></td>
    <td>uint8</td>
    <td>uint8</td>
    <td>int32</td>
  </tr>
</table>

## Rectangle
<table><tr><th>0</th><th>1</th><th>2</th><th>3</th><th>4</th><th>5</th><th>6</th><th>7</th><th>8</th><th>9</th></tr><tr><td>"rectangle"</td><td>x</td><td>y</td><td>width</td><td>height</td><td>colorR</td><td>colorG</td><td>colorB</td><td>colorA</td><td>thickness</td></tr><tr><td></td><td colspan="2">Coordinates of top-left corner</td><td><br></td><td></td><td colspan="4">Color</td><td>Border thickness in pixels or -1 for a filled rectangle</td></tr><tr><td></td><td>int32</td><td>int32</td><td>int32</td><td>int32</td><td>uint8<br></td><td>uint8</td><td>uint8</td><td>uint8</td><td>int32</td></tr></table>

## Triangle

<table>
  <tr>
    <th>0</th>
    <th>1</th>
    <th>2</th>
    <th>3</th>
    <th>4</th>
    <th>5</th>
    <th>6</th>
    <th>7</th>
    <th>8</th>
    <th>9</th>
    <th>10</th>
	<th>11</th>
  </tr>
  <tr>
    <td>"triangle"</td>
    <td>x1</td>
    <td>y1</td>
    <td>x2</td>
    <td>y2</td>
    <td>x3</td>
    <td>y3</td>
    <td>colorR</td>
    <td>colorG</td>
    <td>colorB</td>
    <td>colorA</td>
    <td>thickness</td>
  </tr>
  <tr>
    <td></td>
    <td colspan="2">Point 1</td>
    <td colspan="2">Point 2</td>
    <td colspan="2">Point 3</td>
    <td colspan="4">Color</td>
    <td>Border thickness in pixels or -1 for a filled triangle</td>
  </tr>
  <tr>
    <td></td>
    <td>int32</td>
    <td>int32</td>
    <td>int32</td>
    <td>int32</td>
    <td>int32</td>
    <td>int32</td>
    <td>uint8</td>
    <td>uint8</td>
    <td>uint8</td>
    <td>uint8</td>
    <td>int32</td>
  </tr>
</table>