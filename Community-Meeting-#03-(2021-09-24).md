## Attendees
* Carol Bouchard (<cbouchar@redhat.com>)
* Daniel Lutz (<github227@daniellutz.com.br>)
* Ed Gasiorowski (<ed@amperecomputing.com>)
* John Villalovos (<john@sodarock.com>)
* Martin Styk (<mart.styk@gmail.com>)
* Matej Dujava (<mdujava@gmail.com>)
* Renan Barbosa (<renanrodrigo111@gmail.com>)
* Sam Hayes (<shayes@redhat.com>)

## Topics
### Overall development plans from now on

During the past months, the team was busy dealing with other commitments and errands. From now on, things are well settled and the development process can be resumed.
Until the end of the year, we expect to see some progress in the work on the new Beaker UI and the port of the LabController and Server code to Python 3.

Martin has idea and also some code on the way for the Python 3 port of the Lab Controller. The Server will be harder to move because of the amount and complexity of changes to be made. Also, there should be a redesign in order to support other distros. Renan will have some time on weekends to work on the UI.

No blockers were reported by Carol on how Beaker and Restraint are working for the Red Hat work, neither by Ed or John about the Ampere side - so Beaker 28 is stable on those environments.

### Upstream builds

We want to aim for a solution to build Beaker and Restraint upstream. Koji is the best option for this because the buildroots are usually up to date. The problem of using Koji today is that we don't have an account which the whole team could use to access the builds. Martin to speak to people on Koji's side to check if we can get a Beaker/Restraint service account there.

A second option raised is that we can ask for help from CentosCI, but we may miss something on that side, so Koji is preferred. 
As of today, it is impossible to build restraint outside of Red Hat and having the buildroots available in Koji would help addressing this problem.

#### Different OS/Platforms

If we want to build the Beaker client (or any other component already ported to Python 3) for Ubuntu/Debian, a PPA in Launchpad can be created and maintained by the team. It is possible to set up hooks to pull/push the code from github to a launchpad repository, run a recipe to create the source packages, and send those to the PPAs so they are built for all architectures supported there.

Matej has a working version of the client ported to Arch. There is a naming conflict that needs to be solved (the name Beaker is being used by someone there), but if we manage to resolve this, subpackages can be built and ported to Arch. Matej also says he can port all the other components of Beaker as soon as they are fully implemented in Python 3.

### Beaker
It is clear to everyone that the work we are doing in Beaker is for a "NG" version of Beaker, and we probably have to break functionality from what we have implemented in the current version (28.2). This big change is the best time to re-engineer some of the functionality, so we are able to:
- Get rid of old dependencies and keep the software up-to-date in the future, without excessive technical debt
- Ship Beaker to other distros and import/provision more distros in Beaker

The provisioning of Debian/Ubuntu should be tackled, for instance, during this re-engineering. Other platforms like Oracle or SUSE should also be taken into consideration - even if those are not implemented right away, we need to adjust the data representation of the distros, as well as the provisioning process, to be generic enough to accommodate those and more in the future. 

Currently there are many differences between those distros when compared to the ones supported (even if patially) by Beaker (RHEL, Fedora, CentOS). The main question is how to migrate what we already have to include the aforementioned generic model. John reminds us that he is using custom kickstart files / snippets as a workaround to provision Ubuntu, for instance, but we need to implement this in a maintainable way.

### Restraint
Until the next meeting, Renan will move Restraint to a different organization (as it was discussed before) and notify Carol of the change, so she can assert that nothing breaks in the current builds on the Red Hat side.

As noted above, restraint needs a public CI and build system, so we can have the latest versions in upstream without having to build everything in Red Hat and asking for copies.

Another relevant point is that if we want to provision different distros on Beaker, restraint could be also ported to those distros so we have the packages ready for the testing purposes for anyone that would keep using Restraint as the harness.