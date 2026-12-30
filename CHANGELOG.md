cookbook-clamav CHANGELOG
===============

## 0.1.7

  - Miguel Negrón
    - [f8b0b43] Merge pull request #14 from redBorder/improvement/#28026_cookbook_sbom_deps
  - manegron
    - [1901a25] Add the cookbook dependencies and the installed packages to the SBOM

## 0.1.6

  - Miguel Negrón
    - [294f0ad] Merge pull request #13 from redBorder/improvement/#28023_actions_node24
  - manegron
    - [0f53f86] Update the pinned actions to their Node 24 versions

## 0.1.5

  - Miguel Negrón
    - [0237454] Merge pull request #9 from redBorder/improvement/#27985_pin_ci_tools
  - manegron
    - [3b0b7ba] Pin the CI tools and restrict the workflow token

## 0.1.4

  - Miguel Negrón
    - [0de4841] Merge pull request #8 from redBorder/feature/sbom
  - manegron
    - [0de4841] Generate the SBOM and the vulnerability report of each release

## 0.1.3

  - Miguel Negrón
    - [8dc20d0] Merge pull request #7 from redBorder/improvement/#26794_disable_clamd_by_default
  - manegron
    - [8dc20d0] Merge pull request #7 from redBorder/improvement/#26794_disable_clamd_by_default
    - [518a32e] Dont remove packages on remove action

## 0.1.2

  - manegron
    - [3659ca2] Upload cookbook only if opscode-erchef is active

## 0.1.1

  - ljblancoredborder
    - [5469db4] remove unnecessary file
    - [556a9b6] Setting group virusgroup for clam to include logstash

## 0.1.0

  - Daniel Castro
    - [dc75d29] remove manual db update
    - [eebfe58] change execution order, lint fixes and add safe access to attributes in template
    - [c5bc2f9] Install missing ClamAV packages and add missing configuration

## 0.0.3

  - nilsver
    - [8fdb06f] remove flush cache

## 0.0.2

  - Miguel Negrón
    - [ad77f2a] Add pre and postun to clean the cookbook

## 0.0.1
- Miguel Álvarez
    - Initial release of clamav cookbook
