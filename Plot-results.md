The toolbox allows to plot the states and mechanical energy automatically. The user must provide the output ```dynamical_model``` function (a metadata with system description), initial conditions to the function ```validate_model``` provide the time development of the states of free body description according to initial conditions. Finally, the ```plot_states``` and ```plot_energies``` display the states and energ of the system over time. One expects either the energy decay in the presence of damping or keep reasonably constant except for virtual numerical damping.

```
% Decay time
m_num = sys.model_params(1);
b_num = sys.model_params(2);
T = m_num/b_num;

% Initial conditions [m; m/s]
x0 = [0; 1; 0; 1];

% Time [s]
dt = 0.001;
tf = 20;
t = 0:dt:tf; 

% System modelling
sol = validate_model(sys, t, x0, 0);

x = sol.x;
y = sol.y.';

plot_config.titles = {'$x_1$', '$\dot x_1$', '$x_2$', '$\dot x_2$'};
plot_config.xlabels = {'$t$ [s]', '$t$ [s]', '$t$ [s]', '$t$ [s]'};
plot_config.ylabels = {'$x_1$ $[m]$', '$\dot x_1$ $[m/s]$', '$x_2$ $[m]$', '$\dot x_2$ $[m/s]$'};
plot_config.grid_size = [2, 2];

% States and energies plot
hfigs_states = plot_states(x, y, plot_config);
hfig_energies = plot_energies(sys, x, y);

```