* Beaker goes community as it was put on LTS at Red Hat with no plans for further development
    * fork repos and downstream CI at Red Hat
        * there’s no need for Dolphin anymore
    * OSCI infrastructure is gonna stay maintained the same as before
        * courtesy of Duck?
    * need YUM config from beaker-project.org repo
    * remove “Beaker is a Red Hat community project.” statement from the web site
    * Red Hat associates should stop reaching upstream about issues with the internal instance
        * specifically for the Beaker client, which should be built downstream as well
    * Beaker users can contribute to community and push feature changes for community to review. This can be downstream too but encouraged to do this upstream.
    * Red Hat still can take features from upstream as needed
    * all the required changes are expected to be done by end of March 2021
* what about Restraint?
    * make usable standalone, independent of Beaker
    * split up to own organization
    * CKR/kernel team may want to collaborate on standalone Restraint
    * outside of Red Hat need only Fedoras and RHEL 7+
    * while Red Hat still needs RHEL 5, 6
        * need to test downstream and report upstream
    * will Restraint package be part of Fedora packages? there is no interest in this downstream but can be done upstream
* GitHub organization ownership transfer to Martin
* invite John to GitHub organization proper
* Red Hat OSPO support is available to help building a community
* plans to improve Beaker considerably, add Python 3 support, drop obsolete libraries, modernize UI, etc.
* set up regular community meetings?
* create project/issues to track the Beaker / Red Hat dissociation effort
    * https://github.com/orgs/beaker-project/projects/3
* create wiki for meeting notes, etc.
    * here!
