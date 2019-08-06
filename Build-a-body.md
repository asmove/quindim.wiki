# How to build a body

## Connected to an inertial body

![Pendulum](https://i.stack.imgur.com/r3NMV.png)

```
% Pendulum example
% @Author: Bruno Peixoto

close all
clear all
clc

% The 'real' statement on end is important for inner simplifications
syms tau m b k g Lg real;
syms th thp thpp real;

% Body inertia
I = sym(zeros(3, 3));
I(2, 2) = m*Lg^2;
I(3, 3) = m*Lg^2;

% Position relative to body coordinate system
L = [Lg; 0; 0];

% Bodies transformations
Ts = {T3d(-pi/2, [0; 0; 1], [0; 0; 0]), ...
      T3d(th, [0; 0; 1], [0; 0; 0])};

% Previous body - Inertial, in this case
previous = struct('');

params = [];

% Damper and springs
damper = build_damper(b, [0; 0; 0], [thp; 0; 0]);

pendulum = build_body(m, I, Ts, L, damper, [], ...
                      th, thp, thpp, previous, params);
```

## Connected to a previous body

(The image lacks the spring)

![two_masses](https://i.imgur.com/v6N63CW.png)

```
% Author: Senzu
% Date: 08/01/19

clear all
close all
clc

% Body 1
syms m1 b1 k1 real;
syms x1 x1p x1pp real;

I1 = sym(zeros(3, 3));

T1s = {T3d(0, [0; 0; 1], [x1; 0; 0])};
is_friction_linear1 = true;

% Previous body - Inertial, in this case
% CG position relative to body coordinate system
L1 = [0; 0; 0];

% Body 2
syms x2 x2p x2pp real;
syms m2 b2 k2 real;

% CG position relative to body coordinate system
L2 = [0; 0; 0];

I2 = sym(zeros(3, 3));
T2s = {T3d(0, [0; 0; 1], [x2; 0; 0])};
is_friction_linear2 = true;

% Bodies inertia
damper1 = build_damper(b1, [0; 0; 0], [x1p; 0; 0]);
spring1 = build_spring(k1, [0; 0; 0], [x1; 0; 0]);

previous1 = struct('');
body1 = build_body(m1, I1, T1s, L1, damper1, spring1, ...
                   x1, x1p, x1pp, previous1, []);

% Body 2
previous2 = body1;

damper2 = build_damper(b2, [x1p; 0; 0], [x2p; 0; 0]);
spring2 = build_spring(k2, [x1; 0; 0], [x2; 0; 0]);

body2 = build_body(m2, I2, T2s, L1, damper2, spring2,...
                   x2, x2p, x2pp, previous2, []);
```




