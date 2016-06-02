A polimorfizmus az OOP egyik legjobb funkciója. Megnézünk rá egy kis példát, majd megvizsgáljuk, hogy ugyanezen funkcióra az FP milyen megoldást kínál és az hogyan viszonyul az OOP-s megoldáshoz. Mindezt természetesen Scala nyelven. ;)

Nézzük a példát:
```scala
  sealed trait Shape {
    def point: Point
    def draw: String
  }

  case class Circle(point: Point, radius: Int) extends Shape {
    def draw: String =
      s"Drawing circle at (${point.x}, ${point.y}) Radius: $radius"
  }

  case class Rectangle(point: Point, width: Int, height: Int) extends Shape {
    def draw: String =
      s"Drawing rectangle at (${point.x}, ${point.y}) Width $width, Height $height"
  }

  case class Ellipse(point: Point, width: Int, height: Int) extends Shape {
    def draw: String =
      s"Drawing ellipse at (${point.x}, ${point.y}) Width $width, Height $height"
  }
  ...
  usage:
    shape.draw
```
A fenti példa esetén, bárhol ahol van egy Shape leszármazott objektumunk, ott ha meghívjuk a draw metódust, akkor a megfelelő osztály draw metódusa fog lefutni. Nagyszerű dolog ez a polimorfizmus!

Nézzük meg, hogy FP esetén hogyan tudjuk a fenti működést elérni:
```scala
  sealed trait Shape { def point: Point }
  case class Circle(point: Point, radius: Int) extends Shape
  case class Rectangle(point: Point, width: Int, height: Int) extends Shape
  case class Ellipse(point: Point, width: Int, height: Int) extends Shape

  val draw = (shape: Shape) => shape match {
    case Circle(point, radius) =>
      s"Drawing circle at (${point.x}, ${point.y}) Radius: $radius"
    case Rectangle(point, width, height) =>
      s"Drawing rectangle at (${point.x}, ${point.y}) Width $width, Height $height"
    case Ellipse(point, width, height) =>
      s"Drawing ellipse at (${point.x}, ${point.y}) Width $width, Height $height"
  }
  ...
  usage:
    draw(shape)
```
Mint láthatjuk, itt a pattern matching segítségével tudjuk szétválasztani az egyes leszármazott típusokhoz tartozó működést. A használata pontosan ugyanolyan egyszerű, mint az OOP esetén volt.
- Egyedüli hátránya, hogy megsérti a Single Responsibility Principle-t (SRP), mivel a draw függvényben egyszerre több dolgot is végzünk. Ezt úgy javíthatjuk, hogy minden egyes case esetre egy külön függvényt készítünk és azt hívjuk meg. Ilyenkor egy kicsit terjedelmesebb lesz a kód, de rugalmasabban bővíthetővé és módosíthatóvá válik. 

Van egy másik megoldás is, a PartialFunction siet a segítségünkre! A PartialFunction egy olyan függvényt definiál, amely az input paraméter típus(ok) csak egy részére definiál kimenetet.

Nézzük meg, hogy PartialFunction használata esetén hogyan módosul a fenti kód:
```scala
  sealed trait Shape { def point: Point }
  case class Circle(point: Point, radius: Int) extends Shape
  case class Rectangle(point: Point, width: Int, height: Int) extends Shape
  case class Ellipse(point: Point, width: Int, height: Int) extends Shape

  type ExportShape = PartialFunction[Shape, String]

  val drawCircle: ExportShape = {
    case Circle(point, radius) =>
      s"Drawing circle at (${point.x}, ${point.y}) Radius: $radius"
  }

  val drawRectangle: ExportShape = {
    case Rectangle(point, width, height) =>
      s"Drawing rectangle at (${point.x}, ${point.y}) Width $width, Height $height"
  }

  val drawEllipse: ExportShape = {
    case Ellipse(point, width, height) =>
      s"Drawing ellipse at (${point.x}, ${point.y}) Width $width, Height $height"
  }

  val draw = drawCircle orElse drawEllipse orElse drawRectangle
  ...
  usage:
    draw(shape)
```

Egy nagyon kicsit terjedelmesebb lett a kód, de ugyanolyan szépen különválnak az egyes funkciók, mint OOP esetén.

Tegyük fel, hogy bővíteni szeretnénk a téglalap osztályunkon, szeretnénk lekerekített téglalapokat is megjeleníteni. Vegyünk fel a Rectangle osztályhoz egy smoothing nevű member adatot, ahol 0-100-ig terjedő egész szám mutatja, hogy mennyire kell kerekíteni a sarkokat, 0 esetén egyáltalán nem kell, 100 esetén pedig olyannyira kerekítjük, hogy egy ellipszist kapunk.