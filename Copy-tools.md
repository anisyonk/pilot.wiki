The Pilot uses externally defined copy tools for file transfers. 

Each copytool module relies on following settings to customize file transfer operations:
 - `allowed_schemas`: prioritized list of supported schemas for transfers by given copytool
 - `require_replicas`: indicates if given copytool requires input replicas to be resolved first before stage-in
 - `require_input_protocols`: indicates if given copytool requires input protocols and manual generation of input replicas
 - `require_protocols`: indicates if given copytool requires protocols to be resolved first for stage-out

The current range of supported copy tools is described below.

| Copy tool |Require replicas<br> for stage-in| Require protocols <br>for stage-out| Allowed schemas | description
| ----------|:--:|:--:| ----- |:--|
| `gfal`    |:heavy_check_mark:|:x:| `['srm', 'gsiftp', 'root']` | GFAL2
| `gs`      |:x:|:x:| `['gs', 'srm', 'gsiftp', 'https', 'davs', 'root']` | Google Cloud Storage

[JobMover](../../blob/master/movers/mover.py#L32)