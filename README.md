# EVRP-ND-BSS Instances

This repository contains benchmark instances for an electric vehicle routing setting with battery swapping stations.

The files describe depots, customers, station nodes, available batteries at stations, coordinates, and a fuel or energy consumption parameter. Instance names follow a compact convention based on the underlying customer distribution and instance size.

## Contents

- 60 text instances.
- Customer distributions include `c`, `r`, and `rc` families.
- Instance sizes include small and larger cases, with filenames indicating the number of customers and batteries.

Example filename:

```text
0_mt_c101C5_B3.txt
```

This name indicates an indexed instance derived from a `c101`-style base case, with `C5` customers and `B3` batteries.

## File Structure

Each instance begins with a table of nodes:

- `StringID`: Node identifier.
- `Type`: Node type, such as depot, station, or customer.
- `Batteries`: Number of batteries available at the node, when applicable.
- `x`, `y`: Node coordinates.

The node table is followed by a consumption-rate parameter.

## Suggested Use

These files are intended for computational experiments in electric vehicle routing, battery swapping, and charging or battery availability decisions. Solvers should validate parser assumptions against the header of each file before running large experiments.
