# How to build a system

 Consider for instance the system described [here](https://github.com/brunolnetto/Robotics4fun/wiki/Build-a-body#connected-to-a-previous-body). Then, for the equivalent system, the code to achieve the kinematic and dynamic equations is below.

```
syms g u;

sys.syms = [m1, b1, k1, m2, b2, k2, g];

% Paramater symbolics of the system
sys.model_params = [1, 0, 1, 1, 0, 1, 9.8];

sys.bodies = [body1, body2];

% Gravity utilities
sys.gravity = [0; 0; -g];
sys.g = g;

% Generalized coordinates
sys.q = [x1; x2];
sys.qp = [x1p; x2p];
sys.qpp = [x1pp; x2pp];

% Quasi-velocities
sys.p = [x1p; x2p];
sys.pp = [x1pp; x2pp];

% External excitations
sys.Fq = [0; u];
sys.u = u;

% Sensors
sys.y = [x1; x2];

% State space representation
sys.states = [x1; x2; x1p; x2p];

% Constraint condition
sys.is_constrained = false;

% Kinematic and dynamic model
sys = kinematic_model(sys);
sys = dynamic_model(sys);
```