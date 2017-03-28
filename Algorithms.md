# Two Actions
##### `active` (1): defines that the file is active 
##### `close` (0): defines that the file is closed  


Format Example:
```yaml
filepath: /home/me/documents/project/example/main.go
action: 1
```
# Two Basic Types
### `timer`: records current actions
Always send `action`s to the daemon. If the `filepath` is not existed, create the `timer`, or update the `timer`. `timer` is temporary type. Once it is closed, will be converted to a `segment` in database.
```yaml
filepath: /home/me/documents/project/example/main.go
started: 1490649292
updated: 1490649985
```
### `segment`: logs time blocks
