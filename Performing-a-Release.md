
### Semantic Versioning

This tool follows [Semantic Versioning](https://semver.org/).  In brief:

* `MAJOR` version when you make incompatible API changes,
* `MINOR` version when you add functionality in a backwards compatible manner, and
* `PATCH` version when you make backwards compatible bug fixes.

### Publishing to PyPi

1. **make sure you're on the `main` branch**
    ```console
    git switch main
    ```
2. create a new branch for the release
    ```console
    git checkout -b chore/release-3.2.1
    ```
3. remove the `-dev` suffix in the version in the `pyproject.toml` file, for example to bump from `0.0.4-dev` to `0.0.4`: 
    ```console
    poetry version 3.2.1
    ```
4. commit and push to github
    ```console
    git commit -a -m "chore(release): bump to 3.2.1"
    git push -u origin chore/release-3.2.1
    ```
5. Open a [pull-request](https://github.com/fulcrumgenomics/prymer/pulls) for your branch on GitHub
6. Upon approvals from the codeowner(s), squash and merge the pull request
7. Tag the new commit on the `main` branch with the same SemVer, triggering a publish to PyPi and GitHub:
  - Source distribution
  - Binary distributions for all Python versions and architectures
8. Perform steps 1-6 again to bump to the next development version (e.g. `3.2.2-dev`) 


> [!CAUTION]
> Do not tag the next development version (commit on the `main` branch)**