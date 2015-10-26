# Repository guide

## Repository structure

Repo root (as http) is https://github.com/FlyBase/drosophila-anatomy-developmental-ontology  (although will work as plain http also)

There are three branches off the root:

    fbbt/
    fbdv/
    tools/

fbdv and fbbt have essentially identical file structure underneath.  The following uses fbbt to illustrate

    releases/
        fbbt-simple.obo                # latest official fbbt-simple.obo
        fbbt-non-classified.owl        # latest official fbbt-non-classified.owl
        ...
        YYYY-MM-DD/                    # Dated release version
    src/
        trunk/
            ontologies/                # folder for files to be knitted together at build time
                fbbt-edit.obo                    # master version
                fbbt_auth_attrib_licence.owl     # RDF details license, attribution and editor details   
                ...                              # Optional additional files of OWL axioms
            tools/
                fbbt_Jenkins.sh            # Build script for Jenkins                 
                fbbt_GO_update.sh     # Tests update of imports - used on Jenkins
        branches/
        tags/

The versions immediately under /releases are the latest.  

Following the usual convention - the entire structure under trunk should be (git) copied to make branches or tags.


### Build (fbbt_Jenkins.sh)

Jenkins checks out the whole trunk and then uses /code/fbbt_Jenkins.sh to build on the CI server (nothing gets checked in).  Keeping the release code and the master on the same repo and checking out together makes it easy to trace build failures. The Jenkins job shell script is limited to specifying paths and running fbbt_Jenkins.sh

### Update imports (fbbt_GO_update.sh)

Runs an owltools script that generates a version of fbbt-edit.obo with updates to imported terms from the latest live GO and PATO -simple versions (all terms used in axioms on FBbt terms + paths to root for all following all transitive relation types). The build is on the CI server only - it is used as a test of whether imports break anything. 

To update the live version, you need to rename and save the resulting file from Jenkins - fbbt-merged.obo over fbbt-edit.obo.

### PURL resolution to repo: 

([PURL admin](http://purl.obolibrary.org/))

http://purl.obolibrary.org/obo/fbbt/ is set to a partial redirect\* to:
https://raw.githubusercontent.com/FlyBase/drosophila-anatomy-developmental-ontology/master/fbbt/releases/

(\*Partial-redirect PURLs allow PURLs of type 302 (redirect) to be created which refer to a directory level portion of a URL.)

This is sufficient to give access to various flavours of OWL and OBO file using PURLs that follow the [OBO foundry ID policy](http://www.obofoundry.org/id-policy.shtml)

e.g. http://purl.obolibrary.org/obo/fbbt/fbbt-simple.obo

And similarly to release versions:

http://purl.obolibrary.org/obo/fbbt/2013-06-20/fbbt-non-classified.owl

## General code

Locally maintained code used in the release process lives in

    tools/
        perl_modules/
            trunk/
            releases/
                OboModel.pm # OBO parsing to perl nested data struc
                Gen_EC_def.pm  # for specifying and rolling autodefs with OWL MS like form.
        release_and_checking_scripts/
            trunk/
            tests/
                release_script_tests.sh
                obo_files
                    .
            releases/
                chado_load_checks.pl  # Set of checks for the integrity of OBO files.  Mostly doesn't kill build, but its
        	obo_track_new.pl # tracks name changes
                onto_metrics_calc.pl # Rudimentary metrics calc
                update_EC_defs.pl # incorporated defs rolled by Gen_EC_def.pm
                onto_release.pl # generated a new ontology release.

A Jenkins job checks this out so that it is available for running releases.  It runs release_script_tests.sh (tba) to provide a warning of any major errors in release scripts that could crash releases.