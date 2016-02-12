# Background
Find a human readable way to specify resource access in Openalea both for data, node definitions and inside node definitions. This URI must allow univoque access both locally and remotely for non installed components definition and database query.

I think it's a good idea to keep it close to classic URI/URL definitions, i.e. make the split by urlparse.urlsplit relevant.

* https://en.wikipedia.org/wiki/Dereferenceable_Uniform_Resource_Identifier
* http://www.w3.org/TR/cooluris/

# Others
Other workflows don't really tackle this issue:
* vistrail: all components are installed in a given directory
* galaxy: associate a uuid to each element of a workflow and each workflow, how is dereferencing done?
* Apache Taverna language: [Sculf2](https://taverna.incubator.apache.org/documentation/scufl2)
* [Wf4Ever](http://www.wf4ever-project.org/) : European project for WF specification as Research Object

# Proposition
uri decomposition:
* ~~scheme: a kind of mimetype (deprecated)~~
  - file
  - data
  - func
  - workflow
  - workflow_node
  - ...
* scheme:
  - http: global absolute URI using REST format to point to a given resource
  - py: local URI using python walk mecanism to search installed packages (i.e. change "/" by "." in the path)
  - file: local path to a resource using classical directories traversal


* netloc:
  - pkg@env:pkg_name if using python search mechanism (@env optional)
  - user@domain:port if using rest api
  - none if using local path

* path:
  - replace "/" with "." for python search mechanism
  - path to file containing resource

* query: used to specify version?
  - ?version_min=
  - ?version_max=
  - ?version=

* fragment: local object definition inside file pointed by path

netloc pkg:pkgname allow to use python package traversal method to find resource

# Usecases
* access to a file locally on a computer
  * file:/path/subpath/file.ext

* access to a function defined in a local file on a computer
  * func:/path/subpath/file.py#func_name

* access to a function defined in a python package installed in a local virtual env
  remove @venv if system wide installation or irrelevant
  * func://pkg@venv:package_name/subpackage/module#func_name installed locally

* access to a node definition in a package
  * workflow_node://pkg:package_name/subpackage/node_def.json#node_name

* acces to a node definition on internet no need to install
  package manager can try previous uri and default to this one if nothing installed
  * http://seeweb.com/workflow_node/package/subpackage/node_def.json#node_name

* access to workflow definition:
  * workflow://pkg:package_name/sub/workflow_name.json

* access to data file in python package:
  * data://pkg:package_name/sub/data_file.ext

* access to data piece inside data file in python package
  * data://pkg:package_name/sub/data_file.ext#piece_name

* access to data file by path
  * data:/path/subpath/file.ext

* access to remote data file
  * data://www.provider.com/path/subpath/file.ext

* access to function inside package at least from version 1.0
  * func://pkg:package_name/subpkg/module?version_min=1.0#func_name

# Dereferencing

## Version
* url?version="smth" is the reference URI
* url?version_min="smth" will point to url?version=HEAD
* url?version_max="smth" will point to url?version=version_max
* url without version query will point to url?version=HEAD

## Scheme
* http://provider.com/package/module#func_name is the reference URI
* py://provider.com/package/module#func_name:
  - point to a locally installed python package if it exists
  - point to the http form if package doesn't exist
* py:/package/module#func_name:
  - point to a locally installed python package if it exists
  - relies on reference list of providers to disambiguitate the URL
* no scheme /pth/file.ext is equivalent to file:/pth/file.ext

