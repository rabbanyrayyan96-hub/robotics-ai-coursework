# PID Position Control of a Fork-Type Lifter

Paper-style report on modelling and controlling the vertical lifting mechanism of a forklift. Control Systems final exam project (Group 2).

## Approach
- Plant: DC linear motor driving the fork, modelled as a **second-order electromechanical system** (armature resistance and inductance, back-EMF, load inertia, friction), derived with Newton's second law, Kirchhoff's voltage law and the Laplace transform
- Controller: **PID** tuned to improve rise time, settling time and overshoot compared with the open-loop response
- Goal: precise, fast and stable fork positioning under heavy load

## Files
- `Paper_PID_Fork_Lifter.pdf`: full paper (Indonesian)

## Team
R. M. Syahputra, E. K. Sutrisno, P. A. Tumengkol, A. R. Amrozi, Rayyan Rabbani Basith
