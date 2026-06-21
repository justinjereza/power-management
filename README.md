Power Management Scripts
========================

battery-threshold
-----------------

Assumes there's only one battery on the system.

Shows battery information and allows charging thresholds to be set based on
profiles.

* `battery-threshold` - Shows battery information.
* `battery-threshold profiles` - Shows available profiles.
* `battery-threshold <profile>` - Requires root. Sets the charging thresholds
  as specified in the stated profile.

cpufreq
-------

Shows the currently set performance preference of each CPU core and allows
you to set the same.

* `cpufreq show` - Shows performance preference and frequency scaling
  information of each CPU core.
* `cpufreq <power | balance_power | balance_performance>` - Set the specified
  performance preference for all CPU cores.

pm-intel
--------

Intel CPU required.

Shows the currently set turbo P-state and scaling governor of each CPU core
and allows you to set the same.

* `pm-intel print` - Shows the same information as `cpufreq show` with the
  addition of the turbo P-state.
* `pm-intel <powersave | performance>` - Set the specified frequency scaling
  governor of each CPU core. The `performance` option also enables turbo.

Reference: https://docs.kernel.org/admin-guide/pm/intel_pstate.html
