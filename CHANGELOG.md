# Changelog

## 1.0.7
- [ENHANCEMENT] `mate-opendxp-contributing` covers issue titles

## 1.0.6
- [NEW FEATURE] `opendxp_project` names the security advisories that affect an installed OpenDXP package, with the version that fixes each
- [CHORE] Check dependencies, code and commits for security issues

## 1.0.5
- [ENHANCEMENT] The extension accepts version 8.1 of `symfony/dotenv`, `symfony/http-client` and `symfony/process`

## 1.0.4
- [ENHANCEMENT] `mate-opendxp-contributing` covers the changelog entry, the commit and the pull request of a change to an OpenDXP package

## 1.0.3
- [ENHANCEMENT] `mate-opendxp-dev` leads to `mate-opendxp-tests` for work on tests

## 1.0.2
- [BUGFIX] `opendxp_upgrade_plan` reads the `composer.lock` of a project in a subdirectory of the repository
- [ENHANCEMENT] Requires `symfony/ai-mate` 0.15, whose Composer plugin runs `mate discover` after `composer install` and `composer update`

## 1.0.1
- [BUGFIX] The instructions and the skills refer to the skills by their installed names, such as `mate-opendxp-dev`

## 1.0.0
- [NEW FEATURE] Initial release
- [NEW FEATURE] [HIGHLIGHT] `opendxp_update_options` lists the newer releases of the installed OpenDXP packages,
  `opendxp_upgrade_plan` lists what to do after `composer update`, and the skill `opendxp-upgrade` walks an agent
  through it
  > Let your agent update OpenDXP. It reads the tasks, the opt-in features and the migrations of every package straight
  > from the changelogs and confirms each step with a tool.
