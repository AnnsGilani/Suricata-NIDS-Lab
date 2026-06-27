# Final Project Checklist

Use this checklist before publishing the project to GitHub or sharing it on LinkedIn.

## Project Files

* [ ] `README.md` is created
* [ ] `ETHICAL_USE.md` is created
* [ ] `DEMO_STEPS.md` is created
* [ ] `FINAL_CHECKLIST.md` is created
* [ ] `.gitignore` is created
* [ ] `suricata.yaml` is included
* [ ] `custom-rules/local.rules` is included

## Custom Rules

* [ ] ICMP ping detection rule is included
* [ ] HTTP User-Agent detection rule is included
* [ ] TCP port scan detection rule is included
* [ ] All custom rules have unique `sid` values
* [ ] Rules were tested using Suricata `-T`
* [ ] Suricata configuration loaded successfully

## Reports

* [ ] `reports/icmp-alert-analysis.md` is completed
* [ ] `reports/http-user-agent-alert-analysis.md` is completed
* [ ] `reports/port-scan-alert-analysis.md` is completed
* [ ] Reports explain the alert name, rule, test method, evidence, analysis, and conclusion

## Screenshots

* [ ] `screenshots/custom-suricata-rules.png` is included
* [ ] `screenshots/icmp-alert-verification.png` is included
* [ ] `screenshots/http-user-agent-alert-verification.png` is included
* [ ] `screenshots/port-scan-alert-verification.png` is included
* [ ] `screenshots/project-structure.png` is included
* [ ] Screenshots do not expose sensitive credentials, tokens, or private information

## Alert Verification

* [ ] ICMP alert was generated in `fast.log`
* [ ] ICMP alert was verified in `eve.json`
* [ ] HTTP User-Agent alert was generated in `fast.log`
* [ ] HTTP User-Agent alert was verified in `eve.json`
* [ ] TCP port scan alert was generated in `fast.log`
* [ ] TCP port scan alert was verified in `eve.json`

## Cleanup

* [ ] `venv/` is not uploaded
* [ ] `downloads/` is not uploaded
* [ ] `extracted-rules/` is not uploaded
* [ ] Large rule files are not uploaded
* [ ] Live logs are not uploaded
* [ ] PCAP files are not uploaded
* [ ] Temporary files are removed
* [ ] `.gitignore` excludes unnecessary files

## GitHub Readiness

* [ ] Repository name is professional
* [ ] README explains the project clearly
* [ ] Screenshots display correctly in README
* [ ] Reports open correctly from README links
* [ ] Folder structure is clean
* [ ] GitHub repo does not contain sensitive network data
* [ ] Commit message is clear and professional

## LinkedIn Readiness

* [ ] GitHub repository is public
* [ ] LinkedIn project section includes the GitHub link
* [ ] LinkedIn post explains what was built
* [ ] Post mentions Suricata, NIDS, custom rules, `fast.log`, `eve.json`, and SOC-style investigation
* [ ] Screenshots are attached to the LinkedIn post
* [ ] No sensitive information is visible in shared screenshots

## Final Status

* [ ] Project is ready for GitHub
* [ ] Project is ready for LinkedIn
* [ ] Project is ready to mention in internship applications
