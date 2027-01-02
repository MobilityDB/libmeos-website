---
title: "Julia"
date: 2027-01-02T00:00:00Z
draft: false
---

MEOS.jl is the Julia binding for MEOS. It calls the MEOS C library from Julia
and has the types, the methods and the operators of MobilityDB, each one a
method that Julia dispatches on the types of its arguments. Suitable for data
analysis, simulation and scientific computing over temporal and spatiotemporal
data.

## Resources

* GitHub: https://github.com/MobilityDB/MEOS.jl
* Examples: https://github.com/MobilityDB/MEOS.jl-Examples

## Usage example

```julia
using MEOS

trip = parse(TGeomPoint, "[Point(0 0)@2001-01-01, Point(4 4)@2001-01-03]")
at_tstzspan(trip, parse(TsTzSpan, "[2001-01-02, 2001-01-03]"))
# [POINT(2 2)@2001-01-02 00:00:00+00, POINT(4 4)@2001-01-03 00:00:00+00]
e_intersects(trip, parse(Geometry, "Point(2 2)"))   # true
```
