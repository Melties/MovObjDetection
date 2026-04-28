# Detecting Moving Objects in DAS Recordings

Python project for detecting and tracking moving objects in Distributed Acoustic Sensing (DAS) recordings collected from a fiber optic cable located at Jana Pawła II Street.

The goal is to process DAS strain-rate data, enhance moving-object traces visible as slanted lines, detect those traces, and estimate object velocities.

## Project Overview

Distributed Acoustic Sensing (DAS) converts fiber optic cables into dense vibration sensors. The input data contains strain-rate measurements recorded along a fiber placed near a busy street. Moving objects such as trams, trucks, and cars generate characteristic slanted patterns in the time–space representation of the signal.

This project includes:

- loading DAS `.npy` data files,
- signal statistics and frequency analysis,
- preprocessing and noise reduction,
- extraction of moving-object patterns,
- line detection and grouping,
- velocity estimation,
- optional velocity-over-time analysis,
- clustering of detected objects by signal characteristics.

## Input Data

The dataset consists of 259 NumPy files.

Each file contains a 2D matrix:

```text
axis 0: time
axis 1: space
value: strain rate