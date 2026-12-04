# Changelog

All notable changes to this project will be documented in this file.

## Unreleased

[a989307](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/a98930738971f0c3403a845eb03b7652477ab427)...[9c0ed47](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/9c0ed4758477d2bc6bcffd49f9bf38512211a3e2)

### Bug Fixes

- Run commands in sudo mode ([`3a39ecb`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/3a39ecb2ca2a0862e150d8b79d3f316932b66122))
- Configure wazuh agent with dummmy setup ([`3699b60`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/3699b60fb435cd7981fe8bb31870ddba9cc1bf9c))
- Improve scan script ([`ea9b440`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/ea9b44049a015b72134dca1087a2df084ac2045a))
- Fix way of using template file ([`04d642b`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/04d642b6c34f20b33bca1cba1e87cb9720bd3ca9))
- Fix bats test for linux and macos ([`f4eaf58`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/f4eaf582a02298eb458bd4a0bec6103b32400c4f))
- Enhance Trivy installation logic to check for correct version and handle missing container engine ([`63ee22d`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/63ee22d7d9cdd1222468c6db10b5a8ea6bb6d6bc))
- Update Trivy installation path for macOS and Linux ([`460f003`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/460f003b80f97de1d1e532581aa82e0e7e601d63))
- Correct Trivy version format in installation script ([`fefe5d1`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/fefe5d1c8fc422a918eb509db5861c8b78d87964))
- Update containerd image retrieval logic to handle namespaces correctly ([`df21f23`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/df21f231e23df69b5dc249d3d6becc56c70a05fc))
- Update README to correct workflow badge and installation command ([`7050b4f`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/7050b4fded13863d3f5d4044011575bccfee6043))
- Update Trivy installation command to handle input redirection ([`db97210`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/db97210eaed5374e8952d83482e9e1cddfd805ef)), Signed-off-by:Awambeng Rodrick <awambengrodrick@gmail.com>
- Update Trivy installation to use a temporary script for improved sudo handling ([`6dfe945`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/6dfe945a27ace3f2175bdb17482411dc04e8266c)), Signed-off-by:Awambeng Rodrick <awambengrodrick@gmail.com>
- Update Trivy version to 0.69.3 in installation and uninstall scripts, and adjust test to reflect new version ([`8b8296a`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/8b8296a8016e46658ddba3f48b6895a83ad0221f)), Signed-off-by:Awambeng Rodrick <awambengrodrick@gmail.com>
- Merge all kcov sonarqube.xml reports and remove redundant warning_message ([`e2975a5`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/e2975a5609103b48a795f6b13c196e3ff875ca0d))
- Resolve sonarqube code smells in install scripts ([`0882303`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/0882303f3b25539fe5059804547b244b07d64f11))
- Update script checksums ([`d02830f`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/d02830ff8a3a78675fb13e21a572dd085e520536))
- Guard secret jobs on dependabot PRs and reuse bot branch ([`936981a`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/936981a3a83b49b48ab046d10641039c3f045d5f))
- Skip bot pushes on non-main branches ([`e471d31`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/e471d3119efd9720f2e6464b734bb9b715a84eb7))
- Commit changelog/checksums on PRs instead of protected main ([`9c0ed47`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/9c0ed4758477d2bc6bcffd49f9bf38512211a3e2))

### Documentation

- Add monitoring of trivy scan logs ([`d8e13f3`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/d8e13f34a2649a92a3fa6896f9afb672ba641584))
- Add monitoring of trivy scan logs ([`1a0b48a`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/1a0b48ad222a9a6ea8c351df7ec8f0e648111d08))
- Add test workflow badge ([`8eaf74b`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/8eaf74beccc3f6ba296aaadf5c8b4cfc2db1adab))
- Add core architecture and installation documentation ([`85bca89`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/85bca8990cdddfa328165f10dedf04ab9b7603a6))
- Address review - fix file naming, decoder/rules location, and wording ([`5afeace`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/5afeace9d760828204582be32fb65d7d9009ee93))
- Address review - fix decoder filename, agent_config, and install steps ([`905f7c2`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/905f7c2a76cc8a8190ec8cdd902bb6ab80763b35))
- Fix install URL and simplify decoder/rules section ([`718d8c7`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/718d8c771dc1d794ab57debb12861e7b432580d2))
- Address review - README agent_config wrapper, Snyk typo, uninstall clone notes, macOS restart ([`8c94a97`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/8c94a9730a6e575edec52ba560b51c5b67f4ec75))
- Update ADR-0001 implementation status to Closed and Merged (#13) ([`0d3a3e6`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/0d3a3e6738a0a8d8fb623c7a1ccebf84d438ec8a))
- Record solution implementation for ADR-0002 ([`ad0fb11`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/ad0fb11f7f1d50077092fea75dad7dcde3cf664e))
- Mark secret scanning and push protection enabled ([`992a1bc`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/992a1bc67925560153956e80d423c47bee97433f))

### Features

- Add uninstall script for Trivy with logging and cleanup functions ([`e440290`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/e440290ebd764f406c47e7073412bb7e3f6dea11))
- Seperate install scripts into linux and macos specific scripts ([`2863c7e`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/2863c7e391f7bab334e8897412d0e9a210db01b5))
- Integrate SonarQube scanning workflow ([`1cf6051`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/1cf60518a09d11908eab93ade02d4d90de489049))
- Add Static Application Security Testing workflow ([`3f43065`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/3f430655271912e9b444b128b95a4700f7c6e38b))
- Add gitleaks secret scanning and CI job ([`b323b30`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/b323b30fa09e3bd89f7606f8135f0c463962cc46))

### Miscellaneous Tasks

- Add script to install trivy on hosts: update trivy scan script to consider docker odman and containerd ([`5e0cea6`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/5e0cea66ed76373ed61d2bddd3eb42f496776fe8))
- Create log file if it doesn't exist with install script ([`1e6768a`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/1e6768a0acdb3383805b6c4092816f6a23b5c0a8))
- Create log file if it doesn't exist with install script ([`480baf1`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/480baf1a0d3e2b4c1023651a3ce891e9ded0e54a))
- Add test workflow ([`163eaf3`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/163eaf31274f9525465e2371db6703ab114d11dc))
- Update copyright signature in scan script ([`33a850f`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/33a850fddf7f4b344176605fa72f0155a3b2bde5))
- Update path in which scan script is stored ([`df00ff6`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/df00ff627ea1333008c11ec79505a171eedc221c))
- Improve scan script ([`4e23e0c`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/4e23e0cba638b37dd306ff7a7cbd79914e4b5f31))
- Update scan script path ([`2e43835`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/2e438356a5de4e1db92e7c7c6a4baf0753a791b6))
- Configure for macos ([`5f27454`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/5f27454cd3b583700e98cf86c2682dfb012ab5ed))
- Improve trivy installation logging messages ([`49bd87b`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/49bd87bb297e3157427c5c7b002efd9aca365a23))
- Add SonarQube status badge to README ([`21e1576`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/21e15765c173d8fead76e72dd1fd0a0e1451fc6c))
- Add main reference to SAST shell workflow ([`caa7f3d`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/caa7f3d4a55f4ad9a1d09dbe8e9a9afaa87970f4))
- Add issue and PR templates ([`5fbb5e7`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/5fbb5e78f155575753dc84de5b6540a0fd507637))
- Add DoR/DoD and acceptance criteria to workflow issue templates ([`429c011`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/429c011e5c54dd3acab5f6f437a1434f4f9d0da2))
- Pin actions and use reusable sonarqube workflow supporting forked repos ([`75e8ec9`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/75e8ec91340308cfaf24c0f84452763d4e228d1e))
- Update adorsys-ci-cd-templates reusable workflow SHA to main ([`e339b4d`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/e339b4d0102dda8610152a0bcbb9a7f3b78220db))
- Trigger workflow run with updated token ([`bbe4bef`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/bbe4bef8de3ea18a1323147612154507008c9da8))
- Test sonarqube scan with updated token ([`5760907`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/57609073b6a2d2f59d6fbe8af12a3ce7a7c90571))
- Update checksums.sha256 for modified scripts ([`45afb55`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/45afb55fc706de85829a3dce9c3f4b1bf5e9d428))
- Add dependabot configuration and ADR-0001 (#12) ([`23f1f08`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/23f1f08b04360ba6a6fd3c23b5482fd6619fdf30))

### Refactor

- Rename trivy_scan.sh -> trivy-scan.sh ([`297dfa5`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/297dfa57d5e7d2f3d79f7bef4f0ad798c70c175e))
- Use kcov native sonarqube output and sed normalization ([`471214c`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/471214c000a0644c289dc6851f53098005b5e049))

### Testing

- Add Bats test suite and configure SonarQube coverage reporting ([`2529aec`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/2529aec5fa880234215e3093eba372e0bd1c479d))
- Execute production scripts directly and use apt for kcov ([`5acfaa4`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/5acfaa460e2bfc3c9fba3c96f59db83252693494))
- Make OS guard tests runner-agnostic with MOCK_UNAME_S ([`1da95d3`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/1da95d35634cf07b8ca46245531f8348d44c8e08))

### Add

- Wazuh-trivy config ([`ec3addb`](https://github.com/ADORSYS-GIS/wazuh-trivy/commit/ec3addb42e4ab7c6a925ee9ad121cf191e711f71))

<!-- generated by git-cliff -->
