```coffeescript
TAWK
  id: 'unique_id_in_space_foo',
  space: 'foo'
  pub: {
    video: true,
    audio: true,
  }

for streamid in sb['tawk/foo/streamids']:
  VIDEO
    src: sb['tawk/foo/streams/' + streamid].url
  VOLUME_BAR
    width: '2px'
    height: sb['tawk/foo/streams/' + streamid].volume
```