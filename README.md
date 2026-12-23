**Molecular Dynamics Simulation of Polyethylene**
**Objective**
This research focuses on the atomistic simulation of ballistic impact in polyethylene, with particular emphasis on understanding the underlying damage mechanisms and their evolution across multiple length scales.

This repository presents the molecular dynamics (MD) framework developed and employed in our research to investigate the mechanical response and damage behavior of polyethylene under tensile loading and ballistic impact conditions.

**Repository Description**
The repository contains the LAMMPS input files and interatomic potential files used to perform tensile and ballistic impact simulations on a high-performance computing (HPC) system. All simulations were conducted using LAMMPS (2 August 2023 release) with parallel processing.

**1. Tensile Simulations**
The tensile simulation directory contains:
  1. LAMMPS input files for conducting tensile loading simulations.
  2. AIREBO-Morse interatomic potential files describing the interactions between carbon (C) and hydrogen (H) atoms in polyethylene.
  
  These simulations are designed to investigate the mechanical response, deformation behavior, and damage evolution of polyethylene under tensile loading.

**2. Ballistic Impact Simulations**
The ballistic impact simulation directory contains:
  1. LAMMPS input files for simulating the impact of an iron projectile against polyethylene.
  2. AIREBO-Morse interatomic potential files for describing the interactions within the polyethylene system.
  3. Embedded Atom Method (EAM) potential files for describing the interactions within the iron projectile.
  
  These simulations aim to investigate the dynamic response of polyethylene under high-velocity impact, focusing on damage initiation, propagation, and the associated atomistic deformation mechanisms.

**Software and Computational Framework**
  Molecular Dynamics Software: LAMMPS (2 August 2023 release).
  Computational Platform: High-Performance Computing (HPC).
  Parallelization: MPI-based parallel processing.
  Polyethylene Interatomic Potential: AIREBO-Morse.
  Iron Interatomic Potential: Embedded Atom Method (EAM).
