In general MEI consists following configurable sub-systems:
* backend
* channel

### Backend
Backend is actually a storage that provides persistence for MEI data. For now only two backends provided:
* SQL database
* YML file

Each backend have its own configuration features and possibilities. Only one backend could be configured in MEI in one time (i. e. it is impossible to work with both YML and SQL backend at the same time). Configuration should be provided by `ConfigFacility` class (wrapped snake-yml parser).

### Channel
Channel is a way of communication with MEI. For now only one channel planned - web channel. It should provide simple REST API to shoot minecraft commands via Web interface. Several channels could be used at once. As an example MEI could proceed commands from Web and Skype channels.

Direct command storing in backend sub-system will cause its executions on regular basis.
Channel configuration should be provided as well as backend.

### Schedule Facility
Allows to schedule tasks to run on regular basis. Key component for scheduled commands support. Also handles core watchdog task that make sure command limited by conditions is executed.

Build-in Bukkit schedule system doesn't provide ability to use Cron expressions, so it is better to use external library for scheduled tasks purposes. Let's use `Sundial Scheduling Framework`.

Technically Schedule Facility is an wrapper around [Sundial Scheduling Framework](https://github.com/timmolter/Sundial).

### Init sequence
Following steps are performed after plugin loading:
1. Retrieve plugin configurations.
2. Init and up configured backend.
3. Start Schedule Facility and register watchdog task.
4. Load scheduled tasks and add them to Schedule Facility.
5. Init and up configured channels.

### Shutdown sequence
Following steps are performed on plugin unloading:
1. Stop jobs execution.
2. Stop Schedule Facility.