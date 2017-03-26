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
Channel configuration should be provided by as well as backend.