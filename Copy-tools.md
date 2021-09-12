
The Pilot is capable to use externally defined copy tools or available backend API for file transfers.

The logic implementing file transfer operation for `stage-in` and `stage-out` modes using corresponding library or external tool is isolated into dedicated Pilot [copytool](../../tree/master/pilot/copytool) module.

Each copytool module relies on following settings to configure and customize top Staging workflow (implemented in [Data API](../Pilot-APIs#data-api)) for file transfer operations:

| parameter| type |default value| description
| ---------|:--:|:--:|:--|
|`allowed_schemas`|boolean| _any enabled for PandaQueue_| a prioritized list of supported schemas for transfers by given copytool
|`require_replicas`|boolean|False|indicates if given copytool requires input replicas to be resolved first from `Rucio` before `stage-in`
|`require_input_protocols`|boolean|False|indicates if given copytool requires input protocols and manual generation of input replicas for `stage-in`
|`require_protocols`|boolean|**True**| indicates if given copytool requires protocols to be resolved first for `stage-out`
|`check_availablespace`|boolean|**True**|indicates whether space check should be applied before `stage-in` transfers using given copytool
|`resolve_surl`|handler|-|Get final destination SURL for file to be transferred. Can be customized at the level of specific copytool
|`resolve_replica`|handler|-|Resolve input replica (matched by `domain`) first according to `primary_schemas`, if not found then look up within `allowed_schemas`. Can be customized at the level of specific copytool

The current range of supported copy tools is described below.

| Copy tool |Require replicas<br> for stage-in| Require protocols <br>for stage-out| Allowed schemas | description
| ----------|:--:|:--:| ----- |:--|
| `gfal`    |:heavy_check_mark:|:x:| `['srm', 'gsiftp', 'root']` | GFAL2
| `gs`      |:x:|:x:| `['gs', 'srm', 'gsiftp', 'https', 'davs', 'root']` | Google Cloud Storage
| `mv`      |:x:|:x:| `['gs', 'srm', 'gsiftp', 'https', 'davs', 'root']` | Google Cloud Storage

[JobMover](../../blob/master/movers/mover.py#L32)