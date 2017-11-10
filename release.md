# Release Management in OpenAlea

## github org
First, you (as a developer) have your own repository and have activated the CI services.
Then, you submit a Pull Request to the openalea organisation, once everything is accepted.
Then, here are the different steps:
1. Build and install (locally) the conda package
2. Run the tests
3. Coverage
4. Uload if everything succeed
5. Send a webhook to readthedocs (to build the doc)

## Conda
Each package provides a local conda dir that contains the conda recipe.
It depends on recipes that are either on channels (1st) openalea, (2nd) conda-forge and (3rd) default.

## Continuous Integration 

### Tools
* Travis (openalea/travis-ci.git)
* AppVeyor (openalea/appveyor-ci.git)

### Steps

## Continuous Deployment



## Release


## Proposal

* Everyone depends on the same configuration files (AppVeyor, Travis, CircleCI)
  * Clone openalea.travis_ci in travis.yaml
  * If something is limited / need to be extend, be collaborative. Send an issue and provide a PR.
* Upload
  * There are three different use case
      1. Release (6 months): 
         - openalea-meta knows all its dependencies
         - Each packages have been tagged
         - we define explicitly the version number for each package
         - Everything need to be tested together (integration tests)
         - All the packages are **downloaded** and **uploaded** on openalea channel
         - Use VersionClimber to found the good configuration
      2. Continuous deployment
         - Taged versions are uploaded on openalea channel
         - Other commits are deployed continuously on openalea/develop
          