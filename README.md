# lifeline-operational-proof

A minimal repository used to exercise a delivery workflow end to end: a commit, a pull request, a merge, and two GitHub
Actions deployment jobs (`homolog` and `production`, the latter protected by a required reviewer).

The deployment jobs only print the commit SHA. No application is built or deployed, and `production` here is a test
environment of this repository only.
