# Cloud Result: v52-48

- status: **failed**
- finished: 2026-12-30T03:39:32+00:00
- duration: 0.06s
- files: 1

## Files
- `job.py` (10956 bytes)

## Log tail

```

[stderr]
Traceback (most recent call last):
  File "/home/runner/work/cloud-open-04/cloud-open-04/results/v52-48/job.py", line 199, in <module>
    SPEC = {"domain": "software_opensuse", "category": "software", "base": "https://software.opensuse.org/search?baseproject=ALL&q={q}", "kind": "html_regex", "path": "", "regex": "/package/show\\?package=([A-Za-z0-9_.+-]+)", "fields": {}, "queries": ["ai", "python"], "pages": 1, "cloud": true, "bot": false, "prefix": "https://software.opensuse.org/package/", "opts": {}, "note": "v51 403，云端重试"}
                                                                                                                                                                                                                                                                                                  ^^^^
NameError: name 'true' is not defined. Did you mean: 'True'?

```