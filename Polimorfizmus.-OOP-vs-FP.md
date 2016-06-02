# Polimorfizmus. OOP vs FP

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
```
A fenti példa esetén, akárhol ha van egy Shape leszármazott objektumunk, ha meghívjuk a draw metódust, akkor a megfelelő osztály draw metódusa fog lefutni. Nagyszerű dolog ez a polimorfizmus!