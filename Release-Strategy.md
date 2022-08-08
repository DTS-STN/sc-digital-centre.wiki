The release strategy is designed to mirror the _Branching Strategy_ while ensuring the production deployment has proper segregation and control.

## Environments

### Dynamic

Dynamic Environments will be generated for each dynamic (non-static, non-protected) branch created in GitHub.
This covers the _*Feature_ and _*HotFix_ branches.

### Dev

The Dev Environment will be a static environment, deployed in the development cluster.
It will be auto updated with any changes to the _dev_ branch.

https://sc-digital-centre-dev.bdm-dev.dts-stn.com/

### Staging

_Note: This has often been refereed to as a "Release" environment, but due to the common understanding and use of the word "release" in the department, we have chosen "staging" to avoid any ambiguity when discussing with others who are not familiar with standard practices._

The Staging Environment will be a static environment. 
It will be auto updated with any changes to the _main_ branch.
Tags should be added to the _main_ branch to represent a production ready release candidate.

This environment will also be used to run some additional tests like Manual A11y Audits.

https://sc-digital-centre-staging.bdm-dev.dts-stn.com/

### *Test

TBD - do we need something separate for Performance and Penetration testing or could Staging be used. SRE to provide input/advice.

### Production

This environment will only be updated when approval is granted.
It should be deploying the same container that was previously created to deploy Staging.
Tags should be added to the _main_ branch to represent a production deployment.
It **must** always be manually triggered.
SRE to provide input on Canary, Blue/Green, or another pattern (ideally with Staging).

_It would be ideal to have the approval to deploy on a bi-weekly or monthly basis._