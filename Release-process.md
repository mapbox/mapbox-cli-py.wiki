Releases should be coordinated

### In `mapbox-sdk-py`
* Release branch from master
* Update version in `mapbox/__init__.py`
* Update `CHANGES`
* Commit, PR, review and merge it
* checkout master and pull
* `git tag version` and `git push --tags` (Travis releases for us)

### In `mapbox-cli-py`
* Wait for new sdk version on pypi (otherwise cli might be up on pypi for a short time, depending on a non-existent new sdk version)
* Release branch from master
* Update version in `mapboxcli/__init__.py`
* Update SDK version spec in `setup.py`
* Update change log
* Commit, PR, review and merge it
* checkout master and pull
* `git tag version` and `git push --tags` (Travis releases for us)

## In `homebrew-cli`
Follow https://github.com/mapbox/homebrew-cli/blob/master/release_docs.md