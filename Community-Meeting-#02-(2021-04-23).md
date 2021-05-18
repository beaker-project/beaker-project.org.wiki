## Attendees
* Carol Bouchard (<cbouchar@redhat.com>)
* Daniel Lutz (<github227@daniellutz.com.br>)
* Ed (<ed@amperecomputing.com>)
* Jan Dzurek (<famousgarkin@icloud.com>)
* John Villalovos (<john@sodarock.com>)
* Martin Styk (<mart.styk@gmail.com>)
* Renan Barbosa (<renanrodrigo111@gmail.com>)

## Topics
### Change in Red Hat points of contact for the project
We'd like to welcome Daniel Lutz, who is joining as a Red Hat point of contact for their maintenance work.
Renan Barbosa is not a point of contact from Red Hat anymore, but will continue participating and contributing to the community.

### Future of RHTS
RHTS will be discontinued. There is no point in maintaining it anymore, as `restraint-rhts` should be enough. Besides that, the whole workflow based on RHTS will be discontinued.

### Support for [beaker-core-tasks](https://github.com/beaker-project/beaker-core-tasks)
The way we currently approach the whole task library will be changed, in the sense that Beaker itself will not contain the task RPMs anymore. Core tasks will be affected in two ways:

* They will not be released/published by the Beaker community as RPMs anymore, as Beaker will not have the library, and
* The tasks which still need to be supported will be still maintained in the current git repository, but will be consumed directly as fetched tasks.

### Plans for the restraint versions
Restraint 0.3.3 was released, and it is already made available on the [harness repository](https://beaker-project.org/yum/harness/).

As discussed with the community, restraint will drop support for older versions of RHEL. As of now:
  * 0.3.2 supports and is released for `RHEL5+`. It's available in the yum repositories.
  * 0.3.3 supports and it is released for `RHEL6+`. It is available in the yum repositories for `RHEL7+`.
  * 0.4.0 will be the next version, released for `RHEL7+`, and for current Fedoras as usual.


### Discussions enabled on Beaker and Restraint
[Github discussions](https://docs.github.com/pt/discussions) is a nice feature for the community, enabling us to discuss topics asynchronously, and bringing in more people, ideas and points to the ongoing development of the project. Currently, we have it enabled for [Beaker](https://github.com/beaker-project/beaker/discussions) and [Restraint](https://github.com/beaker-project/restraint/discussions).

Please feel free to open new discussions, comment there, share it with people, so we can make sure that we go forward all together.

### Github organization structure changes

Restraint can be now moved to a different organization and the repository under Beaker can be archived, as discussed in the last meetings. Restraint 0.4.0 will be released from this new codebase.

Current owners of the Beaker organitation are Carol, Marc, Martin and Carol. If you think that you should have a different role, or want to add someone, please contact us.
