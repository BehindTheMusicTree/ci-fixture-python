# ci-fixture-python

Persistent CI fixture of BehindTheMusicTree/github-config (issue #216): CI profile `python`, merge profile `single`.

Used by the rule and CI-policy tests. Its contents stay inert: no workflow, ruleset, secret or dependency is added here.
Tests may push a branch or open a pull request, and must delete them afterwards. The organization rulesets apply to this
repository as to any other; it adds no rule of its own. The fixture is renewed or deleted through its owning issue (`fixture-repos.json`).
