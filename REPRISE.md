# Reprendre le tap

Formula/sonicviz.rb installs the public macOS Apple Silicon release from Bot0m/sonicviz, with Python 3.11, CAVA and pinned upstream wheels. Release 0.4.0 excludes Eye of Phi, slot 2 reserved. Private legacy history stays in Bot0m/sonicviz-private.

For updates, publish an immutable reviewed source/wheel bundle in the source repository, update the URL and SHA-256, validate resource versions and run brew install/test/audit. This is a custom tap, not Homebrew Core. Local source checkout for this tap belongs to the existing SonicViz project under publication/tap.
