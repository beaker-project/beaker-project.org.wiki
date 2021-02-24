## Attendees
* Carol Bouchard (<cbouchar@redhat.com>)
* Jan Dzurek (<jdzurek@redhat.com>)
* John Villalovos (<jvillalovos.ampere@gmail.com>)
* Martin Styk (<mart.styk@gmail.com>)
* Matej Dujava (<mdujava@gmail.com>)
* Renan Barbosa (<rebarbos@redhat.com>)
* Theo Apazoglou (<tapazogl@redhat.com>)

## Topics
### Beaker community takes the lead on the software development
As there is no plans to further develop Beaker inside of Red Hat, there was a decision to gracefully hand over the project roadmap to the upstream community, hereby represented by John Villalovos, Martin Styk, Matej Dujava and Renan Barbosa.

Red Hat will have a downstream Beaker fork and will maintain whatever is needed there for the 28 LTS version, while people from the company may collaborate. The CI that was running inside of Red Hat will not be leveraged by upstream after the dissociation, and there will be a proper replacement.

The 'Beaker is a Red Hat community project' will be removed from the bottom of the [Beaker Project](https://beaker-project.org) website.

Red Hat will maintain all the needed packages to keep 28 LTS functional for its own purposes.
Red Hat associates will have two options for collaboration:
* For what matters only to the instance running in-house, they can collaborate directly downstream
* For what is related to the software itself, they can engage upstream
Changes in upstream might be backported to 28 LTS when it is desired and feasible.

The infrastructure that is currently leveraged for the website and related repositories will keep being maintained by Red Hat without any need for change, as part of the [OSCI](https://osci.io/) initiative.

The dissociation effort is being tracked in [this github project](https://github.com/orgs/beaker-project/projects/3). All the required changes are expected to be done by end of March 2021.

### Future of Restraint
The plans for restraint are to make it a standalone test harness. As of today, some of this functionality is there, but the idea is to extend it to the point it does not rely on Beaker for any kind of test.

Restraint should be split up to a new Organization in Github, and be treated as a standalone project, not part of Beaker project. Initial community will be the same at first, but more collaboration is expected in the future (maybe from CKI?) given the current importance of the tool for the testing.

Red Hat is interested in keeping Restraint runnable in RHEL5+, and will test any new code downstream and report if something goes wrong. There will be collaboration from Red Hat's side, and mutual collaboration to implement new features and ensure the compatibility.

There is legitimate interest that Restraint will be shipped as a Fedora package. There was an initiative in the past and the first steps towards it were done, and now it will be resumed by Martin Styk.

### Future of Beaker
After the dissociation is complete, permissions will be reviewed. The idea is to have John Villalovos, Marc Dequenes (<duck@redhat.com>) and Martin Styk have Owner permissions, and add the other people as Members.

As stated before, Red Hat [OSPO](https://community.redhat.com/) team is available for any help with the community work.

Beaker future has some high level goals as:
* Port all the codebase to Python 3
* Drop dependency on obsolete libraries
* Modernize the UI
* Add support for other Linux distros

The roadmap will be discussed in further community meetings.

### Meetings and discussions
There should be monthly community meetings. Those should be short and aimed to wrap up the state of the project and the main decisions taken. In all of those meetings there should be someone responsible for taking notes and compiling them. This wiki will have the meeting notes published to track history of the discussions.