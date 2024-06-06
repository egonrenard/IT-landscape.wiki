_**Welcome to my CI/CD Introduction**_


# Here I will give an introduction about CI/CD
<img src="https://github.com/egonrenard/IT-landscape/blob/ec6c9b7ede25c126f0c580625947989c606d4c86/cicd.png" width="400" height="170">

## What is a CI/CD pipeline?
CI/CD, short for **C**ontinuous **I**ntegration and **C**ontinuous **D**eployement/**D**elivery,  is a method for frequently delivering application to customers where nearly all steps are automated.

This is often seen as a solution for **large development teams** that want to avoid all **integration problems**. Such inegration problems arises when developers and system administrators workd independently on the development of an application without coordinated processes. 

Ci , **Continuous Integration** involves regularly merging code changes from multiple contributors into a shard repository, several times a day. While CD, **Continuous Delivery** is used to ensure that the software can be released to production at any time by automated testing and a streamlined release process but you still need a manual approval before deployement. While with **Continuous Deployement** the whole release process will be automated. Every change that passes the tests is deployed to production. 

In short, with CI/CD, developers can **automate the process** of building, testing, and deploying code changes, reduce the risk of human errors and enable faster iterations.


## The history of CI/CD?
Continuous Integration came first. It's the practice of regularly merging all developers working codebases with the main branch, potentially multiple times per day and is was proposed by Grady Booch in 1991.

End 1990's developers were recognizing that they needed to release more frequently, they didn't really had the tools to make that easier. Software was still largely being tested and delivered by hand. In 2001 the release of CruiseControl, the first open source tool to make continuous delivery easier, made it possible for developers to release more often.

How ever CI/CD didn't become mainstream until early 2010's. IN 2011 Jenkins was released and quickly overtook CruiseControl and remains in wide use today. The succes of jenkins led to the release of many other similar tools like Team City and Bamboo.

Most major cloud providers offer native CI/CD tools of their own. They support dozens of languages and build environments, know how to deal with cloud native technologies like Docker and Kubernetes and integrate directly with other services to handle deplooyment or analytics.


## Why do we use CI/CD?
With CI/CD, companys can continuously roll out new features and updates while simultaneously monitoring and optimizing the performance of their platform or software. CI/CD pipelines have a streamlined and automated approach to the development, deployment and maintenance of data solutions. By accelerating development cycles, reducting risks and fostering continuous improvement, these pipelines help organizations leverage their data platform to their fullest potential.

Here are some benifits of CI/CD:

1. **Better sofware quality**: The automaed tests and monitoring ensure higher software quality and a better user experience.
1. **Faster development cycles**: By regular integration and automatic deployement, teams can deliver new features and updates to users more quickly.
1. **Fewer errors and bugs**: Automated tests reducte the likelihood of errors and help quickly identify issues.
1. **Provides automatic roll-back**: In case of issues, CI/CD systems can automatically revert to the last stable version, minimizing downtime.
1. **Recuded costs**: Automation reduces manual labor and the costs associated with fixing bugs
1. **Scalability**: CI/CD processes can easyli scale to accomodate larger teams and more complex projects.



### Next page <**[How to start](CICD_start)**>
