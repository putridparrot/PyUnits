# Build

py -m unittest

# Deploy to PyPI

Increase the version in setup.cfg and merge to main. The Build workflow publishes any version that isn't on PyPI yet, using the trusted publisher set up on pypi.org.
