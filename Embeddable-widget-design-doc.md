# Example Usage

```coffeescript
TAWK
  space: 'foo'
  id: 'unique_id_in_space_foo'
  pub:
    video: true
    audio: true

for conn in sb['tawk/foo/connections']:
  VIDEO
    srcObject: conn.srcObject
  if conn.audio # not muted
    VOLUME_BAR
      width: '10px'
      height: conn.volume
```

## TAWK widget
The TAWK widget establishes "presence" in a space, with support for publishing audio and video streams. Here is a description of its parameters:

### space (string, required)
All

### id (string, optional)
Any string that is unique for the given space.