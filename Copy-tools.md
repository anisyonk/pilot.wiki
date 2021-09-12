The Pilot uses externally defined copy tools for file transfers. The current range of supported copy tools is described below.

| Copy tool |require_replicas| allowed_schemas | description
| ----------|:--:| -----|--:|
| `gfal`    |:white_check_mark:| `json ['srm', 'gsiftp', 'root']` | GFAL2
| `gs`      |<ul><li>[x] </li></ul>| `json ['srm', 'gsiftp', 'root']` | GFAL2


[JobMover](../../blob/master/movers/mover.py#L32)