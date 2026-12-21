# Upstream

`icm-architect/` is an unmodified copy of [RinDig/icm-architect](https://github.com/RinDig/icm-architect) at commit `8bc2f5610d3843b3ffa31a142effe6b6337fef3c`, MIT licensed (see `icm-architect/LICENSE`).

It's kept here as a reference so that upstream changes can be diffed and merged into `../folder-agent-architect/`. Install the combined skill, not this copy.

To refresh it:

```bash
rm -rf upstream/icm-architect
git clone --depth 1 https://github.com/RinDig/icm-architect upstream/icm-architect
rm -rf upstream/icm-architect/.git
diff -r upstream/icm-architect/references folder-agent-architect/references
```
