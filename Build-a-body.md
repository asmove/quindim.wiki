# How to build a body

## Connected to an inertial body

![Pendulum](https://i.stack.imgur.com/r3NMV.png)

```
% The 'real' statement on end is important for inner simplifications
syms T m g Lg real;
syms th thp thpp real;

% Body inertia
I = sym(zeros(3, 3));
I(2, 2) = m*Lg^2;
I(3, 3) = m*Lg^2;

% Position relative to body coordinate system
L = [0; 0; Lg];

% Bodies transformations
Ts = {T3d(-pi/2, [0; 0; 1], [0; 0; 0]),
      T3d(th, [0; 0; 1], [0; 0; 0])};

% In this example is useless - The joint does no have friction
is_friction_linear = true;

% Previous body - Inertial, in this case
previous = struct('');

params = [];

pendulum = build_body(m, I, sym(0), Ts, L, th, thp, thpp, ...
                      is_friction_linear, previous, params);
```

## Connected to a previous body

![two_masses](https://i.imgur.com/v6N63CW.png)

```
% Author: Senzu
% Date: 08/01/19

clear all
close all
clc

% Body 1
syms m1 b1 real;
syms x1 x1p x1pp real;

I1 = sym(zeros(3, 3));

T1s = {T3d(0, [0; 0; 1], [x1; 0; 0])};
is_friction_linear1 = true;

% Previous body - Inertial, in this case
% CG position relative to body coordinate system
L1 = [0; 0; 0];

% Body 2
syms x2 x2p x2pp real;
syms m2 b2 real;

% CG position relative to body coordinate system
L2 = [0; 0; 0];

I2 = sym(zeros(3, 3));
T2s = {T3d(0, [0; 0; 1], [x2; 0; 0])};
is_friction_linear2 = true;

% Bodies inertia
previous1 = struct('');
body1 = build_body(m1, I1, b1, T1s, L1, x1, x1p, x1pp, ...
                      is_friction_linear1, previous1, []);

% Body 2
previous2 = body1;

body2 = build_body(m2, I2, b2, T2s, L1, x2, x2p, x2pp, ...
                      is_friction_linear2, previous2, []);
```




