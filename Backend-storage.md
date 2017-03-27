MEI storage persists following data:
* commands limited with conditions and control flag, but not succeed last execution (MEI pool).
* commands scheduled to execute on regular basis (MEI schedule).

MEI pool data structure:
* **command** - command itself, e. g. `set time 0`
* **conditions** - a list of limitations applied to command, e. g. `user_online player`
* **uid** - unique identifier of command, e. g. `4df2-flkd8-0034-d8v0`

MEI schedule data structure:
* **command** - command itself
* **conditions** - a list of limitations applied to command
* **uid** - unique identifier of command
* **schedule** - quartz cron expression that defines execution schedule, e. g. `*/3 * * * * ?`