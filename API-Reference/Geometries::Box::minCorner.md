[`ArborX`](Home) / [Geometries](Geometries) / [`ArborX::Box`](Geometries%3A%3ABox)

# `ArborX::Box<DIM, Coordinate>::minCorner()`
```C++
KOKKOS_FUNCTION
constexpr auto &minCorner(); // (1)

KOKKOS_FUNCTION
constexpr auto const &minCorner() const; // (2)
```
1) Returns a reference to the corner with minimal coordinates. This can be used to modify the corner.
2) Returns a constant reference to the corner with minimal coordinates.
