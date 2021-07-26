# Maintaining flight chandra_models repository on HEAD

Optionally, visit https://api.github.com/repos/sot/chandra_models/releases/latest to see the latest production release (just
as a sanity check to the code below).

On HEAD in Ska3:

```
version=`python -c 'from xija.get_model_spec import get_github_version; print(get_github_version())'`
echo $version

cd /proj/sot/ska/data/chandra_models

git fetch origin --no-tag
git fetch origin --no-tag refs/tags/${version}:refs/tags/${version}
git checkout ${version}

# Confirm expected version tag
git log

# Confirm other branches / commits
git log --graph --pretty=oneline --all
```
