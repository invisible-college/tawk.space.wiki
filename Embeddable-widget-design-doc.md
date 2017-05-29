# Start with example usage

```coffeescript
TAWK
  id: 'unique_id_in_space_foo',
  space: 'foo'
  pub: {
    video: true,
    audio: true,
  }

for conn in sb['tawk/foo/connections']:
  VIDEO
    srcObject: conn.srcObject
  if conn.audio # not muted
    VOLUME_BAR
      width: '10px'
      height: conn.volume
```
