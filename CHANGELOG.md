# Changelog / 变更日志

本项目遵循 [Keep a Changelog](https://keepachangelog.com/) 格式，版本号采用 [Semantic Versioning](https://semver.org/)。
This project follows [Keep a Changelog](https://keepachangelog.com/) and [Semantic Versioning](https://semver.org/).

## [0.1.0] - 2026-12-14 (Asia/Shanghai) / 2026-12-14

### Added / 新增
- 建立「现代有机电化学合成（synthetic organic electrochemistry）」候选课题仓库：以电流作氧化剂/还原剂替代化学计量有毒或昂贵试剂，覆盖 Baran 团队 2016 Nature 电化学烯丙基 C–H 氧化、2019 Science 受锂电池启发的可放大安全电化学 Birch 还原、2017 Chem. Rev. 综述与 ElectraSyn 2.0 商业化。
- Initial candidate repository for modern synthetic organic electrochemistry: electric current as an oxidant/reductant replacing stoichiometric toxic or expensive reagents, covering the Baran group's 2016 Nature electrochemical allylic C–H oxidation, 2019 Science scalable safe electrochemical Birch reduction inspired by Li-ion-battery chemistry, the 2017 Chem. Rev. survey, and the commercial ElectraSyn 2.0 instrument.
- 中英双语 README（README.md / README.en.md），章节逐条对齐。
- Bilingual READMEs (README.md / README.en.md) with section-by-section alignment.
- Lean 4 开放命题 stub（Topic.lean），`candidateStatement` 占位、`sorry` 未证。
- Lean 4 open-problem stub (Topic.lean) with placeholder `candidateStatement` and unproved `sorry`.
- Apache-2.0 许可声明；lakefile.toml、lean-toolchain、.gitignore。
- Apache-2.0 license; lakefile.toml, lean-toolchain, .gitignore.

### Notes / 说明
- 「有望获奖」为基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- "Potential recognition" is a topic-selection judgment based on public prominence and influence; it is not a prediction of an award and not original research.
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过，`sorry` 不代表已完成证明。
- No Lean toolchain or Mathlib cache in the cloud; lake build is not guaranteed, and `sorry` does not mean a completed proof.
