Convars documentation.
The plugin will generate a cfg file named *sm_customvotes_redux.cfg*.

* **sm_cv_tf2_reset_wavefailed**

Default Value: 0

When enabled, the votes passes will be reset to 0 when a wave is failed (TF2 Mann vs Machine).
This can be used, for example, to allow only a single vote to give players extra credits in mvm, but allows the vote to be used again if they fail a wave.

Limitations: **All votes** will be reset, currently it's not possible to select which votes you want to reset using this feature.

* **sm_cv_autoban**

Default Value: 0

Should the plugin automatically ban players who evade votes?

* **sm_cv_bantype**

Default Value: 0

Should the plugin use local banning or ban via SourceBans?

* **sm_cv_banduration**

Default Value: 15

The ban duration in minutes.

* **sm_cv_cancelvote**

Default Value: 1

Cancel pending votes when the server changes level?

* **sm_cv_debug**

Default Value: 0

Enables debug mode. Logs additional information, useful if you're having issue with the plugin.