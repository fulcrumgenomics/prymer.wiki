
### Publishing to PyPi

1. **make sure you're on the `main` branch**

2. remove the `-dev` suffix in the version in the `pyproject.toml` file, for example to bump from `0.0.4-dev` to `0.0.4`: 
```console
$ poetry version 0.0.4
```
3. create a new branch for the release
```console
git checkout -b chore/release-0.0.4
```
4. commit and push to github
```console
git commit -a -m "chore(release): bump to 0.0.4"
git push -u origin chore/release-0.0.4
```
5. Open a [pull-request](https://github.com/fulcrumgenomics/prymer/pulls) for your branch on GitHub
6. Upon approvals from the codeowner(s), squash and merge the pull request
7. Tag the new commit on the `main` branch with the same SemVer, triggering a publish to PyPi and GitHub:
  * Source distribution
  * Binary distributions for all Python versions and architectures

TODO: bump to the next dev version, same process as above, but without the tagging