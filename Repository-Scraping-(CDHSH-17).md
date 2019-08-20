## PEiD

( [https://www.softpedia.com/get/Programming/Packers-Crypters-Protectors/PEiD-updated.shtml](https://www.softpedia.com/get/Programming/Packers-Crypters-Protectors/PEiD-updated.shtml) )

PEiD is an intuitive application that relies on its user-friendly interface to detect packers, cryptors and compilers found in PE executable files. Limitation is that only exe files can be used in this program.

## Linguist

( [https://github.com/github/linguist](https://github.com/github/linguist) )

This library is used on GitHub.com to detect blob languages, ignore binary or vendored files, suppress generated files in diffs, and generate language breakdown graphs.

**Limitation: **Had issues installing on windows. There seems to be issues with c compilers not being installed. Possible fix is to use linux.

## Bitbucket Cloud API

( [https://developer.atlassian.com/bitbucket/api/2/reference/](https://developer.atlassian.com/bitbucket/api/2/reference/) )

The rest API seems to only be useful when information is being retrieved when one already has access to key information such as name and id of particular objects. Note that you can get the repos an user has worked on but it doesn’t provide us anymore information that the JIRA implementation.

## Nodegit

( [https://www.nodegit.org/guides/repositories/](https://www.nodegit.org/guides/repositories/) )

This is a Node.js library that allows for git functions to be executed programmatically.

# Strategy for determining the languages used by a person:

1. Clone Repository
2. Get log for each file (using git log -- \[filename\])
3. Populate a list of all the people that made changes to that particular file
4. Use linguist to determine the programming language used in that file

**Limitation:**

* Linguist cannot determine if there is a specific library being used. Ex if nodejs is used in the project it would only show up as javascript. Only the high level languages and technologies will can be determined using this method
* The amount of file log data and information to be stored from this would be quite large. Leads to questions about feasibility in a large scale when there could be millions of files.