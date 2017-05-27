```coffeescript
TAWK
  id: 'unique_id_for_midnight_scholar_in_space_foo',
  name: 'Midnight Scholar',
  space: 'foo'
  pub: {
    video: true,
    audio: true,
  }

for streamid in sb['tawk/foo/streamids']:
  VIDEO
    src: sb['tawk/foo/streams/' + streamid]
  VOLUME_BAR
```