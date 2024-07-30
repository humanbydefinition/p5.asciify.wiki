# Usage

Similar to [`p5.js`](https://p5js.org/), `p5.asciify` provides global functions that can be used within the sketches `preload()`, `setup()`, and `draw()` functions to customize the ASCII conversion and apply various effects during setup or runtime.

<hr/>

### `loadAsciiFont()`

`loadAsciiFont(font | fontPath): void`

Loads a custom font for the ASCII conversion. The font can be either a [`p5.Font`](https://p5js.org/reference/#/p5.Font) object or a path to a font file.

> [!TIP]
> For a list of free and awesome textmode/pixel fonts that have been tested to work well with `p5.asciify`, check out the `Resources` section.

> [!NOTE]
> You can use any font you prefer, but be aware that not all fonts are fully compatible with `p5.asciify`. Some fonts may cause poor ASCII conversion due to overlapping characters in the generated texture that contains all the selected characters.

#### Parameters

- **font**: `p5.Font` - A p5.Font object.
- or
- **fontPath**: `string` - A path to a font file.

#### Usage Context

| Function  | Usable? |
|-----------|-----------|
| `preload()` | ✓       |
| `setup()`   | ✓       |
| `draw()`    | ✓       |

#### Example

```javascript
function preload() {
  loadAsciiFont('path/to/awesome/font.ttf');
}

function setup() {
  createCanvas(800, 800, WEBGL);
}

function draw() {
  background(0);
  noStroke();
  rotateX(radians(frameCount * 3));
  rotateY(radians(frameCount));
  directionalLight(255, 255, 255, 0, 0, -1);
  torus(200, 50);
}
```

<hr/>

### `setAsciiOptions()`

`setAsciiOptions(options): void`

Sets the global options for the ASCII conversion.

#### Parameters

- **options**: `Object` - An object containing the global options for the ASCII conversion. The object can contain the following properties:

  - **`common`**: `Object` - Shared settings for both edge- and brightness-based ASCII conversion.
  - **`brightness`**: `Object` - Settings for the brightness-based ASCII conversion.
  - **`edge`**: `Object` - Settings for the edge-based ASCII conversion.

#### Usage Context

| Function  | Usable? |
|-----------|-----------|
| `preload()` | ✓       |
| `setup()`   | ✓       |
| `draw()`    | ✓       |


#### **`common` options**
Shared settings for both edge- and brightness-based ASCII conversion.

| Option                | Type    | Default | Description                                                                                                                                                                                                 |
|-----------------------|---------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `fontSize`            | `number`  | `16`       | The size of the font used for the ASCII conversion. Allowed values range from `1` *L(° O °L)* to `512`. It is recommended to use a font size that is a power of 2, such as 2, 4, 8, 16, 32, 64, etc. |

#### **`brightness` options**

| Option                | Type    | Default  | Description                                                                                                                                                                                                 |
|-----------------------|---------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `enabled`             | `boolean` | `true`     | A boolean value indicating whether the brightness-based ASCII conversion should be enabled.                                                                                                      |
| `characters`          | `string`  | `'0123456789'` | A string containing the characters to be used for the ASCII conversion. The characters are used in order of appearance, with the first character representing the darkest colors and the last character representing the brightest colors. |
| `characterColorMode`  | `number`  | `0`        | The mode used for the color of the characters used for the ASCII conversion. Allowed values are `0` *(sampled)* and `1` *(fixed)*. <br/> - `0` *(sampled)*: The color of a character is determined by sampling the central pixel of the cell it occupies on the canvas. <br/> - `1` *(fixed)*: The color of a character is determined by the `characterColor` property. |
| `characterColor`      | `string`  | `'#ffffff'` | The color of the characters used for the ASCII conversion. Only used if the `characterColorMode` is set to `1` *(fixed)*.                                                     |
| `backgroundColorMode` | `number`  | `1`        | The mode used for the color of the background of a cell, not covered by the character. Allowed values are `0` *(sampled)* and `1` *(fixed)*. <br/> - `0` *(sampled)*: The color of a character is determined by sampling the central pixel of the cell it occupies on the canvas. <br/> - `1` *(fixed)*: The color of a character is determined by the `backgroundColor` property. |
| `backgroundColor`     | `string`  | `'#000000'` | The color of the background of a cell, not covered by the character. Only used if the `backgroundColorMode` is set to `1` *(fixed)*.                                          |
| `invertMode`          | `boolean` | `false`    | A boolean value indicating whether the background and character color should swap.                                                                                                    |
| `rotationAngle`       | `number`  | `0`        | The angle of rotation in degrees, which is applied to all characters from the brightness-based ASCII conversion.                                                                                                    |

#### **`edge` options**  

The edge-based ASCII conversion settings include all the brightness-based settings seen above indipendently, as well as the following additional options:

| Option                | Type    | Default | Description                                                                                                                                                                                                 |
|-----------------------|---------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `sobelThreshold`      | `number`  | `0.5`      | The threshold value used for the Sobel edge detection algorithm.                                                                                                    |
| `sampleThreshold`     | `number`  | `16`      | The threshold value used when downscaling the sobel framebuffer to the grid size.                                                                                                    |

> [!NOTE]
> The default values for the `brightness` and `edge` options are almost identical, with the exception being the `enabled` and `characters` properties. For edge-based ASCII conversion, `enabled` is set to `false` by default, and the default character set is `'-/|\\-/|\\'`. For the edge-based ASCII conversion, it is mandatory to provide exactly 8 characters.

#### Example

```javascript
function setup() {
  createCanvas(800, 800, WEBGL);
  
  // Passing an options object that contains only a subset of possible options is also valid!
  setAsciiOptions({ 
    common: {
        fontSize: 8,
    },
    brightness: {
        enabled: true,
        characters: "0123456789",
        characterColor: "#ffffff",
        characterColorMode: 0,
        backgroundColor: "#000000",
        backgroundColorMode: 1,
        invertMode: false,
        rotationAngle: 0,
    },
    edge: {
        enabled: true,
        characters: "-/|\\-/|\\",
        characterColor: '#ffffff',
        characterColorMode: 1,
        backgroundColor: '#000000',
        backgroundColorMode: 1,
        invertMode: false,
        rotationAngle: 0,
        sobelThreshold: 0.15,
        sampleThreshold: 16,
    }
});
}

function draw() {
  background(0);
  noStroke();
  rotateX(radians(frameCount * 3));
  rotateY(radians(frameCount));
  directionalLight(255, 255, 255, 0, 0, -1);
  torus(200, 50);
}
```

