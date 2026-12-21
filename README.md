# processing-latex
**Beautiful typesetting with Processing.**

The `PTeX` class makes it easy to display mathematical notation in Processing using `PShape` objects. Under the hood, it uses [JLaTeXMath](https://github.com/opencollab/jlatexmath) to render math notation as `SVG`s.

## Example
The following example converts a LaTeX string to a `PShape` object, then displays it.

```java
import io.mcintyre.latex.*;

void setup() {
  size(640, 360);

  PShape theorem = PTeX.toPShape("x(T) = x(0) + \\int_0^T dt \\, x'");
  shapeMode(CENTER);
  shape(theorem, width * 0.5, height * 0.5);
}
```
